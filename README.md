# Server-Side Tracking with GTM Server Container

A complete guide for implementing unified tracking across multiple domains using Google Tag Manager Server-Side Container, first-party JavaScript, and PHP server-side events.

---

## Table of Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Benefits](#benefits)
4. [GTM Server Container Setup](#gtm-server-container-setup)
5. [First-Party JavaScript Tracker](#first-party-javascript-tracker)
6. [PHP Server-Side Tracker](#php-server-side-tracker)
7. [GTM Server Configuration](#gtm-server-configuration)
8. [Event Reference](#event-reference)
9. [Troubleshooting](#troubleshooting)

---

## Overview

This implementation uses a hybrid approach for tracking across multiple domains with a single GA4 property and Facebook Pixel:

- **First-party JavaScript** handles high-volume, low-value events (page views, clicks, scrolls)
- **PHP server-side** handles high-value conversion events (purchases, signups, leads)
- **GTM Server Container** receives all events and distributes to GA4, Facebook CAPI, Google Ads, AdRoll, etc.

---

## Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                     Your PHP Sites                           │
│              (site1.com, site2.com, site3.com)               │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│   Browser Events (page views, clicks, scrolls, add to cart) │
│   ↓                                                          │
│   First-party JS (/js/tracker.js)                            │
│   ↓                                                          │
│   sendBeacon → track.yourdomain.com                          │
│                                                              │
│   ─────────────────────────────────────────────────────────  │
│                                                              │
│   Conversion Events (purchase, signup, lead)                 │
│   ↓                                                          │
│   PHP Server-side (with user data enrichment)                │
│   ↓                                                          │
│   cURL → track.yourdomain.com                                │
│                                                              │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
                 ┌─────────────────────────┐
                 │  GTM Server Container   │
                 │  track.yourdomain.com   │
                 │  (Docker, self-hosted)  │
                 └────────────┬────────────┘
                              │
         ┌────────────────────┼────────────────────┐
         ▼                    ▼                    ▼
      ┌─────┐            ┌─────────┐          ┌─────────┐
      │ GA4 │            │ FB CAPI │          │ AdWords │
      └─────┘            └─────────┘          │ AdRoll  │
                                              └─────────┘
```

---

## Benefits

| Benefit | Description |
|---------|-------------|
| **Bypass ad blockers** | Server-side requests come from your domain, not blocked by browser extensions |
| **First-party data** | All tracking goes through your domain first, improving data quality |
| **Unified tracking** | Single GA4 property and Facebook Pixel across all your domains |
| **Better attribution** | Server-side events include user data for improved matching |
| **Improved page speed** | Fewer client-side scripts, faster page loads |
| **Data control** | Enrich events with server-side data before sending to platforms |
| **Future-proof** | Works as third-party cookies phase out |

### When to Use Each Method

| Event Type | Method | Reason |
|------------|--------|--------|
| Page views | JavaScript | High volume, low value |
| Clicks, scrolls | JavaScript | Browser-only events |
| Add to cart | JavaScript | Nice to have, not critical |
| View content | JavaScript | Engagement tracking |
| **Purchases** | **PHP** | Guaranteed delivery, real order data |
| **Signups** | **PHP** | User data enrichment, validation |
| **Leads** | **PHP** | Duplicate prevention, data accuracy |

---

## GTM Server Container Setup

### Prerequisites

- Docker and Docker Compose installed on your server
- A subdomain for tracking (e.g., `track.yourdomain.com`)
- SSL certificate for the subdomain
- GTM Server Container created in Google Tag Manager

### Step 1: Create GTM Server Container

1. Go to [tagmanager.google.com](https://tagmanager.google.com)
2. Click **Create Container**
3. Select **Server** as the target platform
4. Choose **Manually provision tagging server**
5. Copy the `CONTAINER_CONFIG` string (long base64 value)

### Step 2: Docker Compose Configuration

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  gtm-server:
    image: gcr.io/cloud-tagging-10302018/gtm-cloud-image:stable
    container_name: gtm-server
    ports:
      - "8080:8080"
    environment:
      - CONTAINER_CONFIG=YOUR_CONTAINER_CONFIG_STRING_HERE
      - RUN_AS_PREVIEW_SERVER=false
      - PORT=8080
      - GOOGLE_CLOUD_PROJECT=your-project-id
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/healthz"]
      interval: 30s
      timeout: 10s
      retries: 3

  # Optional: Preview/Debug server
  gtm-preview:
    image: gcr.io/cloud-tagging-10302018/gtm-cloud-image:stable
    container_name: gtm-preview
    ports:
      - "8081:8080"
    environment:
      - CONTAINER_CONFIG=YOUR_CONTAINER_CONFIG_STRING_HERE
      - RUN_AS_PREVIEW_SERVER=true
      - PORT=8080
    restart: unless-stopped
    profiles:
      - debug
```

### Step 3: Nginx Reverse Proxy

Create Nginx configuration for `track.yourdomain.com`:

```nginx
server {
    listen 80;
    server_name track.yourdomain.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name track.yourdomain.com;

    ssl_certificate /etc/letsencrypt/live/track.yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/track.yourdomain.com/privkey.pem;
    
    # SSL settings
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256;
    ssl_prefer_server_ciphers off;

    # Proxy settings
    location / {
        proxy_pass http://localhost:8080;
        proxy_http_version 1.1;
        
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # Important for geo location detection
        proxy_set_header X-Forwarded-Host $host;
        
        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }

    # Health check endpoint
    location /healthz {
        proxy_pass http://localhost:8080/healthz;
        access_log off;
    }
}
```

### Step 4: Start the Container

```bash
# Start GTM Server
docker-compose up -d gtm-server

# Check logs
docker-compose logs -f gtm-server

# Start preview server for debugging (optional)
docker-compose --profile debug up -d gtm-preview
```

### Step 5: Verify Installation

```bash
# Health check
curl https://track.yourdomain.com/healthz

# Should return: ok
```

---

## First-Party JavaScript Tracker

Create `/js/tracker.js` and host it on your domain:

```javascript
/**
 * First-Party GTM Server Tracker
 * Host this file on your own domain: /js/tracker.js
 */
(function() {
  'use strict';

  // Configuration
  const CONFIG = {
    gtmServerUrl: 'https://track.yourdomain.com',
    measurementId: 'G-XXXXXXXXXX',
    debug: false
  };

  // Utility: Get cookie value
  function getCookie(name) {
    const match = document.cookie.match(new RegExp('(^| )' + name + '=([^;]+)'));
    return match ? decodeURIComponent(match[2]) : null;
  }

  // Utility: Set cookie
  function setCookie(name, value, days, domain) {
    const d = new Date();
    d.setTime(d.getTime() + days * 24 * 60 * 60 * 1000);
    let cookie = `${name}=${encodeURIComponent(value)};expires=${d.toUTCString()};path=/;SameSite=Lax`;
    if (domain) cookie += `;domain=${domain}`;
    document.cookie = cookie;
  }

  // Generate UUID v4
  function generateUUID() {
    if (crypto.randomUUID) {
      return crypto.randomUUID();
    }
    return 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, function(c) {
      const r = Math.random() * 16 | 0;
      const v = c === 'x' ? r : (r & 0x3 | 0x8);
      return v.toString(16);
    });
  }

  // Get or create Client ID (persistent across sessions)
  function getClientId() {
    let cid = getCookie('_cid');
    if (!cid) {
      cid = generateUUID();
      // Set for 2 years, cross-subdomain if needed
      setCookie('_cid', cid, 730);
    }
    return cid;
  }

  // Get or create Session ID (expires after 30 min inactivity)
  function getSessionId() {
    let sid = sessionStorage.getItem('_sid');
    let lastActivity = sessionStorage.getItem('_sid_time');
    const now = Date.now();
    
    // Session expires after 30 minutes of inactivity
    if (!sid || !lastActivity || (now - parseInt(lastActivity)) > 30 * 60 * 1000) {
      sid = Date.now().toString(36) + Math.random().toString(36).substr(2, 9);
      sessionStorage.setItem('_sid', sid);
    }
    
    sessionStorage.setItem('_sid_time', now.toString());
    return sid;
  }

  // Get engagement time
  let engagementStart = Date.now();
  function getEngagementTime() {
    return Date.now() - engagementStart;
  }

  // Build base payload
  function buildPayload(eventName, params) {
    const payload = new URLSearchParams({
      v: '2',
      tid: CONFIG.measurementId,
      cid: getClientId(),
      sid: getSessionId(),
      en: eventName,
      dl: window.location.href,
      dr: document.referrer || '',
      dt: document.title || '',
      sr: `${screen.width}x${screen.height}`,
      vp: `${window.innerWidth}x${window.innerHeight}`,
      ul: navigator.language || '',
      _et: getEngagementTime(),
      // Facebook cookies for CAPI matching
      _fbc: getCookie('_fbc') || '',
      _fbp: getCookie('_fbp') || ''
    });

    // Add event parameters
    if (params && typeof params === 'object') {
      Object.entries(params).forEach(([key, value]) => {
        if (value === null || value === undefined) return;
        
        if (typeof value === 'number') {
          payload.append(`epn.${key}`, value);
        } else if (typeof value === 'object') {
          payload.append(`ep.${key}`, JSON.stringify(value));
        } else {
          payload.append(`ep.${key}`, String(value));
        }
      });
    }

    return payload;
  }

  // Send tracking request
  function send(eventName, params) {
    const payload = buildPayload(eventName, params);
    const url = `${CONFIG.gtmServerUrl}/g/collect`;

    if (CONFIG.debug) {
      console.log('[Tracker]', eventName, Object.fromEntries(payload));
    }

    // Use sendBeacon for reliability (works even on page unload)
    if (navigator.sendBeacon) {
      const blob = new Blob([payload.toString()], { type: 'application/x-www-form-urlencoded' });
      navigator.sendBeacon(url, blob);
    } else {
      // Fallback to fetch with keepalive
      fetch(url, {
        method: 'POST',
        body: payload.toString(),
        headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
        keepalive: true
      }).catch(() => {});
    }
  }

  // Public API
  const Tracker = {
    // Track custom event
    track: function(eventName, params) {
      send(eventName, params);
    },

    // Track page view
    pageView: function(params) {
      send('page_view', {
        page_title: document.title,
        page_location: window.location.href,
        page_path: window.location.pathname,
        ...params
      });
    },

    // Track view item (product page)
    viewItem: function(item) {
      send('view_item', {
        currency: item.currency || 'USD',
        value: item.price || 0,
        items: JSON.stringify([{
          item_id: item.id,
          item_name: item.name,
          item_category: item.category || '',
          price: item.price || 0,
          quantity: 1
        }])
      });
    },

    // Track add to cart
    addToCart: function(item) {
      send('add_to_cart', {
        currency: item.currency || 'USD',
        value: item.price * (item.quantity || 1),
        items: JSON.stringify([{
          item_id: item.id,
          item_name: item.name,
          item_category: item.category || '',
          price: item.price || 0,
          quantity: item.quantity || 1
        }])
      });
    },

    // Track begin checkout
    beginCheckout: function(cart) {
      send('begin_checkout', {
        currency: cart.currency || 'USD',
        value: cart.value || 0,
        items: JSON.stringify(cart.items || [])
      });
    },

    // Track search
    search: function(searchTerm) {
      send('search', { search_term: searchTerm });
    },

    // Track form submission
    formSubmit: function(formName, formId) {
      send('form_submit', {
        form_name: formName,
        form_id: formId || ''
      });
    },

    // Track outbound link click
    outboundClick: function(url) {
      send('click', {
        link_url: url,
        outbound: true
      });
    },

    // Track scroll depth
    scrollDepth: function(percent) {
      send('scroll', { percent_scrolled: percent });
    },

    // Track video engagement
    videoProgress: function(videoTitle, percent) {
      send('video_progress', {
        video_title: videoTitle,
        video_percent: percent
      });
    },

    // Set user ID (call after login)
    setUserId: function(userId) {
      setCookie('_uid', userId, 730);
    },

    // Enable debug mode
    debug: function(enabled) {
      CONFIG.debug = enabled !== false;
    }
  };

  // Auto-track page view on load
  function autoTrackPageView() {
    Tracker.pageView();
  }

  if (document.readyState === 'complete') {
    autoTrackPageView();
  } else {
    window.addEventListener('load', autoTrackPageView);
  }

  // Auto-track SPA navigation (History API)
  const originalPushState = history.pushState;
  const originalReplaceState = history.replaceState;

  history.pushState = function() {
    originalPushState.apply(this, arguments);
    setTimeout(autoTrackPageView, 0);
  };

  history.replaceState = function() {
    originalReplaceState.apply(this, arguments);
    setTimeout(autoTrackPageView, 0);
  };

  window.addEventListener('popstate', autoTrackPageView);

  // Auto-track scroll depth (25%, 50%, 75%, 90%)
  let scrollMarks = { 25: false, 50: false, 75: false, 90: false };
  
  function checkScrollDepth() {
    const scrollTop = window.pageYOffset || document.documentElement.scrollTop;
    const docHeight = document.documentElement.scrollHeight - window.innerHeight;
    const scrollPercent = Math.round((scrollTop / docHeight) * 100);

    Object.keys(scrollMarks).forEach(mark => {
      if (!scrollMarks[mark] && scrollPercent >= mark) {
        scrollMarks[mark] = true;
        Tracker.scrollDepth(parseInt(mark));
      }
    });
  }

  let scrollTimeout;
  window.addEventListener('scroll', function() {
    clearTimeout(scrollTimeout);
    scrollTimeout = setTimeout(checkScrollDepth, 150);
  }, { passive: true });

  // Auto-track outbound links
  document.addEventListener('click', function(e) {
    const link = e.target.closest('a');
    if (link && link.hostname !== window.location.hostname) {
      Tracker.outboundClick(link.href);
    }
  });

  // Expose to global scope
  window.gtmTrack = Tracker.track;
  window.gtmPageView = Tracker.pageView;
  window.Tracker = Tracker;

})();
```

### Usage in HTML

```html
<!DOCTYPE html>
<html>
<head>
    <title>Your Page</title>
    <!-- Load tracker early, but defer execution -->
    <script src="/js/tracker.js" defer></script>
</head>
<body>
    <!-- Your content -->
    
    <script>
    // Track custom events
    document.querySelector('.add-to-cart').addEventListener('click', function() {
        Tracker.addToCart({
            id: 'SKU-001',
            name: 'Widget Pro',
            price: 29.99,
            category: 'Widgets',
            quantity: 1
        });
    });

    // Track product view
    Tracker.viewItem({
        id: 'SKU-001',
        name: 'Widget Pro',
        price: 29.99,
        category: 'Widgets'
    });

    // Track search
    document.querySelector('#search-form').addEventListener('submit', function(e) {
        Tracker.search(document.querySelector('#search-input').value);
    });

    // Track form submission
    document.querySelector('#contact-form').addEventListener('submit', function() {
        Tracker.formSubmit('Contact Form', 'contact-form');
    });

    // Enable debug mode in development
    // Tracker.debug(true);
    </script>
</body>
</html>
```

---

## PHP Server-Side Tracker

Create `GTMServerTracker.php` for server-side conversion tracking:

```php
<?php
/**
 * GTM Server-Side Tracker
 * Use for high-value conversion events: purchases, signups, leads
 */

class GTMServerTracker
{
    private string $gtmServerUrl = 'https://track.yourdomain.com';
    private string $measurementId = 'G-XXXXXXXXXX';
    private bool $debug = false;

    public function __construct(string $measurementId = null, string $gtmServerUrl = null)
    {
        if ($measurementId) {
            $this->measurementId = $measurementId;
        }
        if ($gtmServerUrl) {
            $this->gtmServerUrl = $gtmServerUrl;
        }
    }

    /**
     * Enable debug mode
     */
    public function setDebug(bool $debug): self
    {
        $this->debug = $debug;
        return $this;
    }

    /**
     * Track purchase/transaction
     * 
     * @param array $order Order data with keys: id, total, currency, tax, shipping, items
     * @param array|null $user User data with keys: id, email, phone
     */
    public function trackPurchase(array $order, ?array $user = null): void
    {
        $items = array_map(function($item) {
            return [
                'item_id' => $item['id'] ?? $item['sku'] ?? '',
                'item_name' => $item['name'] ?? '',
                'item_category' => $item['category'] ?? '',
                'price' => floatval($item['price'] ?? 0),
                'quantity' => intval($item['quantity'] ?? 1)
            ];
        }, $order['items'] ?? []);

        $this->send('purchase', [
            'transaction_id' => $order['id'],
            'value' => floatval($order['total']),
            'currency' => $order['currency'] ?? 'USD',
            'tax' => floatval($order['tax'] ?? 0),
            'shipping' => floatval($order['shipping'] ?? 0),
            'items' => json_encode($items)
        ], $user);
    }

    /**
     * Track user signup/registration
     * 
     * @param array $user User data with keys: id, email, phone
     * @param string $method Signup method (email, google, facebook, etc.)
     */
    public function trackSignup(array $user, string $method = 'email'): void
    {
        $this->send('sign_up', [
            'method' => $method
        ], $user);
    }

    /**
     * Track lead generation
     * 
     * @param array|null $user User data
     * @param float|null $value Lead value
     * @param string|null $source Lead source
     */
    public function trackLead(?array $user = null, ?float $value = null, ?string $source = null): void
    {
        $params = [];
        if ($value !== null) {
            $params['value'] = $value;
            $params['currency'] = 'USD';
        }
        if ($source !== null) {
            $params['lead_source'] = $source;
        }
        
        $this->send('generate_lead', $params, $user);
    }

    /**
     * Track subscription start
     * 
     * @param array $subscription Subscription data
     * @param array|null $user User data
     */
    public function trackSubscription(array $subscription, ?array $user = null): void
    {
        $this->send('subscribe', [
            'transaction_id' => $subscription['id'] ?? '',
            'value' => floatval($subscription['value'] ?? 0),
            'currency' => $subscription['currency'] ?? 'USD',
            'subscription_type' => $subscription['type'] ?? '',
            'subscription_period' => $subscription['period'] ?? ''
        ], $user);
    }

    /**
     * Track refund
     * 
     * @param string $transactionId Original transaction ID
     * @param float $value Refund amount
     * @param array|null $items Refunded items (optional)
     */
    public function trackRefund(string $transactionId, float $value, ?array $items = null): void
    {
        $params = [
            'transaction_id' => $transactionId,
            'value' => $value,
            'currency' => 'USD'
        ];
        
        if ($items) {
            $params['items'] = json_encode($items);
        }
        
        $this->send('refund', $params);
    }

    /**
     * Track custom event
     * 
     * @param string $eventName Event name
     * @param array $params Event parameters
     * @param array|null $user User data
     */
    public function track(string $eventName, array $params = [], ?array $user = null): void
    {
        $this->send($eventName, $params, $user);
    }

    /**
     * Send event to GTM Server Container
     */
    private function send(string $eventName, array $params = [], ?array $user = null): void
    {
        $clientId = $this->getClientId();
        $clientIp = $this->getClientIp();
        $userAgent = $_SERVER['HTTP_USER_AGENT'] ?? '';

        // Build payload
        $payload = [
            'v' => '2',
            'tid' => $this->measurementId,
            'cid' => $clientId,
            'sid' => $this->getSessionId(),
            'en' => $eventName,
            'dl' => $this->getCurrentUrl(),
            'dr' => $_SERVER['HTTP_REFERER'] ?? '',
            '_uip' => $clientIp,
            // Facebook cookies for CAPI matching
            '_fbc' => $_COOKIE['_fbc'] ?? '',
            '_fbp' => $_COOKIE['_fbp'] ?? ''
        ];

        // Add user data (hashed for privacy)
        if ($user) {
            if (!empty($user['id'])) {
                $payload['uid'] = $user['id'];
                $payload['ud.external_id'] = $this->hashValue((string)$user['id']);
            }
            if (!empty($user['email'])) {
                $payload['ud.em'] = $this->hashValue(strtolower(trim($user['email'])));
            }
            if (!empty($user['phone'])) {
                // Remove non-digits and hash
                $phone = preg_replace('/\D/', '', $user['phone']);
                $payload['ud.ph'] = $this->hashValue($phone);
            }
            if (!empty($user['first_name'])) {
                $payload['ud.fn'] = $this->hashValue(strtolower(trim($user['first_name'])));
            }
            if (!empty($user['last_name'])) {
                $payload['ud.ln'] = $this->hashValue(strtolower(trim($user['last_name'])));
            }
            if (!empty($user['city'])) {
                $payload['ud.ct'] = $this->hashValue(strtolower(trim($user['city'])));
            }
            if (!empty($user['country'])) {
                $payload['ud.country'] = strtolower(trim($user['country']));
            }
        }

        // Add event parameters
        foreach ($params as $key => $value) {
            if ($value === null) continue;
            
            if (is_numeric($value) && !is_string($value)) {
                $payload["epn.{$key}"] = $value;
            } else {
                $payload["ep.{$key}"] = (string)$value;
            }
        }

        // Send request
        $this->sendRequest($payload, $clientIp, $userAgent);
    }

    /**
     * Send HTTP request to GTM Server
     */
    private function sendRequest(array $payload, string $clientIp, string $userAgent): void
    {
        $url = "{$this->gtmServerUrl}/g/collect";
        $body = http_build_query($payload);

        if ($this->debug) {
            error_log("[GTMTracker] Sending to {$url}: " . json_encode($payload));
        }

        $ch = curl_init($url);
        curl_setopt_array($ch, [
            CURLOPT_POST => true,
            CURLOPT_POSTFIELDS => $body,
            CURLOPT_HTTPHEADER => [
                'Content-Type: application/x-www-form-urlencoded',
                "X-Forwarded-For: {$clientIp}",
                "User-Agent: {$userAgent}"
            ],
            CURLOPT_RETURNTRANSFER => true,
            CURLOPT_TIMEOUT_MS => 1000,  // 1 second timeout
            CURLOPT_NOSIGNAL => 1,
            CURLOPT_SSL_VERIFYPEER => true
        ]);

        $response = curl_exec($ch);
        $httpCode = curl_getinfo($ch, CURLINFO_HTTP_CODE);
        $error = curl_error($ch);
        curl_close($ch);

        if ($this->debug) {
            error_log("[GTMTracker] Response: HTTP {$httpCode}, Error: {$error}");
        }
    }

    /**
     * Get client IP address
     */
    private function getClientIp(): string
    {
        $headers = [
            'HTTP_CF_CONNECTING_IP',     // Cloudflare
            'HTTP_X_FORWARDED_FOR',      // Proxy
            'HTTP_X_REAL_IP',            // Nginx
            'REMOTE_ADDR'                // Direct
        ];

        foreach ($headers as $header) {
            if (!empty($_SERVER[$header])) {
                $ips = explode(',', $_SERVER[$header]);
                $ip = trim($ips[0]);
                if (filter_var($ip, FILTER_VALIDATE_IP)) {
                    return $ip;
                }
            }
        }

        return $_SERVER['REMOTE_ADDR'] ?? '0.0.0.0';
    }

    /**
     * Get or generate Client ID
     */
    private function getClientId(): string
    {
        // Try to get from cookie (set by JS tracker)
        if (!empty($_COOKIE['_cid'])) {
            return $_COOKIE['_cid'];
        }

        // Try GA cookie
        if (!empty($_COOKIE['_ga'])) {
            $parts = explode('.', $_COOKIE['_ga']);
            if (count($parts) >= 4) {
                return $parts[2] . '.' . $parts[3];
            }
        }

        // Generate new one
        return $this->generateUUID();
    }

    /**
     * Get or generate Session ID
     */
    private function getSessionId(): string
    {
        if (!empty($_COOKIE['_sid'])) {
            return $_COOKIE['_sid'];
        }

        return base_convert((string)time(), 10, 36) . bin2hex(random_bytes(4));
    }

    /**
     * Get current page URL
     */
    private function getCurrentUrl(): string
    {
        $protocol = (!empty($_SERVER['HTTPS']) && $_SERVER['HTTPS'] !== 'off') ? 'https' : 'http';
        $host = $_SERVER['HTTP_HOST'] ?? 'localhost';
        $uri = $_SERVER['REQUEST_URI'] ?? '/';
        
        return "{$protocol}://{$host}{$uri}";
    }

    /**
     * Generate UUID v4
     */
    private function generateUUID(): string
    {
        $data = random_bytes(16);
        $data[6] = chr(ord($data[6]) & 0x0f | 0x40);
        $data[8] = chr(ord($data[8]) & 0x3f | 0x80);
        
        return vsprintf('%s%s-%s-%s-%s-%s%s%s', str_split(bin2hex($data), 4));
    }

    /**
     * Hash value using SHA256 (for PII)
     */
    private function hashValue(string $value): string
    {
        return hash('sha256', $value);
    }
}
```

### Usage Examples

```php
<?php
require_once 'GTMServerTracker.php';

// Initialize tracker
$tracker = new GTMServerTracker('G-XXXXXXXXXX', 'https://track.yourdomain.com');

// Enable debug mode in development
// $tracker->setDebug(true);

// ============================================
// TRACK PURCHASE (after successful payment)
// ============================================
$tracker->trackPurchase(
    [
        'id' => 'ORDER-12345',
        'total' => 99.99,
        'currency' => 'USD',
        'tax' => 8.50,
        'shipping' => 5.99,
        'items' => [
            [
                'id' => 'SKU-001',
                'name' => 'Widget Pro',
                'category' => 'Widgets',
                'price' => 49.99,
                'quantity' => 2
            ]
        ]
    ],
    [
        'id' => $user_id,
        'email' => $user_email,
        'phone' => $user_phone,
        'first_name' => $user_first_name,
        'last_name' => $user_last_name
    ]
);

// ============================================
// TRACK SIGNUP (after successful registration)
// ============================================
$tracker->trackSignup(
    [
        'id' => $new_user_id,
        'email' => $user_email
    ],
    'email'  // or 'google', 'facebook', etc.
);

// ============================================
// TRACK LEAD (after form submission)
// ============================================
$tracker->trackLead(
    [
        'email' => $lead_email,
        'phone' => $lead_phone
    ],
    50.00,      // Lead value (optional)
    'contact_form'  // Lead source (optional)
);

// ============================================
// TRACK SUBSCRIPTION
// ============================================
$tracker->trackSubscription(
    [
        'id' => 'SUB-12345',
        'value' => 29.99,
        'currency' => 'USD',
        'type' => 'premium',
        'period' => 'monthly'
    ],
    [
        'id' => $user_id,
        'email' => $user_email
    ]
);

// ============================================
// TRACK REFUND
// ============================================
$tracker->trackRefund('ORDER-12345', 49.99);

// ============================================
// TRACK CUSTOM EVENT
// ============================================
$tracker->track('custom_event', [
    'category' => 'engagement',
    'action' => 'download',
    'label' => 'whitepaper-2024'
]);
```

---

## GTM Server Configuration

### Step 1: Add GA4 Client

In your GTM Server Container:

1. Go to **Clients** → **New**
2. Select **GA4** client type
3. Configure:
   - Client name: `GA4 Client`
   - Default GA4 paths: enabled
4. Save

### Step 2: Add GA4 Tag

1. Go to **Tags** → **New**
2. Select **Google Analytics: GA4** tag type
3. Configure:
   - Measurement ID: `G-XXXXXXXXXX`
   - Send to: `Google Analytics`
4. Trigger: All Events
5. Save

### Step 3: Add Facebook CAPI Tag

1. Go to **Templates** → **Search Gallery**
2. Search for "Facebook Conversions API"
3. Add to workspace
4. Create new tag:
   - Tag type: Facebook Conversions API
   - Pixel ID: Your Facebook Pixel ID
   - Access Token: Your Facebook CAPI Access Token
   - Configure event mapping:
     - `page_view` → `PageView`
     - `purchase` → `Purchase`
     - `add_to_cart` → `AddToCart`
     - `generate_lead` → `Lead`
     - `sign_up` → `CompleteRegistration`
     - `begin_checkout` → `InitiateCheckout`
5. Trigger: All Events (or specific events)
6. Save

### Step 4: Add Google Ads Conversion Tag

1. Go to **Tags** → **New**
2. Select **Google Ads Conversion Tracking**
3. Configure:
   - Conversion ID: Your Google Ads Conversion ID
   - Conversion Label: Your Conversion Label
4. Trigger: Purchase events only
5. Save

### Step 5: Add AdRoll Tag (HTTP Request)

For platforms without official templates:

1. Go to **Tags** → **New**
2. Select **HTTP Request**
3. Configure:
   - URL: `https://s.adroll.com/conversion/YOUR_ADROLL_ID`
   - Method: POST
   - Headers: `Content-Type: application/json`
   - Body:
     ```json
     {
       "conversion_value": {{Event Value}},
       "currency": "USD",
       "order_id": {{Transaction ID}}
     }
     ```
4. Trigger: Purchase events only
5. Save

### Step 6: Create Variables

Create these server-side variables for use in tags:

| Variable Name | Type | Configuration |
|---------------|------|---------------|
| Event Name | Event Data | Parameter: `event_name` |
| Event Value | Event Data | Parameter: `value` |
| Transaction ID | Event Data | Parameter: `transaction_id` |
| User Email (Hashed) | Event Data | Parameter: `ud.em` |
| User Phone (Hashed) | Event Data | Parameter: `ud.ph` |
| User ID | Event Data | Parameter: `uid` |
| Page URL | Event Data | Parameter: `page_location` |
| Client ID | Event Data | Parameter: `client_id` |
| IP Address | Request Data | Request header: `X-Forwarded-For` |
| User Agent | Request Data | Request header: `User-Agent` |

### Step 7: Create Triggers

| Trigger Name | Type | Conditions |
|--------------|------|------------|
| All Events | Custom | Event Name matches RegEx `.*` |
| Page View | Custom | Event Name equals `page_view` |
| Purchase | Custom | Event Name equals `purchase` |
| Add to Cart | Custom | Event Name equals `add_to_cart` |
| Lead | Custom | Event Name equals `generate_lead` |
| Signup | Custom | Event Name equals `sign_up` |

### Step 8: Publish

1. Click **Submit** in GTM
2. Add version name and description
3. Click **Publish**

---

## Event Reference

### Standard Events

| Event Name | Description | Key Parameters |
|------------|-------------|----------------|
| `page_view` | Page load | `page_title`, `page_location` |
| `view_item` | Product view | `item_id`, `item_name`, `value` |
| `add_to_cart` | Add to cart | `item_id`, `item_name`, `value`, `quantity` |
| `begin_checkout` | Start checkout | `value`, `items` |
| `purchase` | Completed purchase | `transaction_id`, `value`, `items` |
| `sign_up` | User registration | `method` |
| `generate_lead` | Lead form submit | `value`, `lead_source` |
| `search` | Site search | `search_term` |
| `scroll` | Scroll depth | `percent_scrolled` |

### Event Mapping to Platforms

| Your Event | GA4 | Facebook | Google Ads |
|------------|-----|----------|------------|
| `page_view` | `page_view` | `PageView` | - |
| `view_item` | `view_item` | `ViewContent` | - |
| `add_to_cart` | `add_to_cart` | `AddToCart` | - |
| `begin_checkout` | `begin_checkout` | `InitiateCheckout` | - |
| `purchase` | `purchase` | `Purchase` | Conversion |
| `sign_up` | `sign_up` | `CompleteRegistration` | Conversion |
| `generate_lead` | `generate_lead` | `Lead` | Conversion |

---

## Troubleshooting

### Check GTM Server Health

```bash
# Health endpoint
curl https://track.yourdomain.com/healthz
# Should return: ok

# Check Docker logs
docker-compose logs -f gtm-server
```

### Debug JavaScript Tracker

```javascript
// Enable debug mode
Tracker.debug(true);

// Check in browser console for [Tracker] logs
```

### Debug PHP Tracker

```php
// Enable debug mode
$tracker->setDebug(true);

// Check PHP error log for [GTMTracker] entries
```

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| No data in GA4 | Wrong Measurement ID | Verify `G-XXXXXXXXXX` in both JS and PHP |
| No geo data | IP not forwarded | Check `X-Forwarded-For` header in Nginx config |
| Events not firing | CORS or SSL issue | Ensure tracking domain has valid SSL |
| Facebook not matching | Missing user data | Pass hashed email/phone in server events |
| High latency | Sync requests | Use async curl in PHP, sendBeacon in JS |

### Verify Events in GTM Preview

1. Start preview server: `docker-compose --profile debug up -d gtm-preview`
2. Open GTM Server Container in browser
3. Click **Preview** button
4. Enter your site URL
5. Trigger events and watch them appear in preview

### Test Event Delivery

```bash
# Test direct to GTM Server
curl -X POST "https://track.yourdomain.com/g/collect" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "v=2&tid=G-XXXXXXXXXX&cid=test-client-123&en=test_event"
```

---

## Security Considerations

1. **Always use HTTPS** for your tracking subdomain
2. **Hash all PII** (email, phone) before sending to GTM
3. **Validate origins** if needed - add CORS headers in Nginx
4. **Rate limit** if exposed to public - add rate limiting in Nginx
5. **Keep Docker image updated** - regularly pull latest GTM image

---

## Checklist

- [ ] GTM Server Container created
- [ ] Docker container deployed and running
- [ ] Nginx reverse proxy configured with SSL
- [ ] `track.yourdomain.com` DNS configured
- [ ] JavaScript tracker hosted on your domain(s)
- [ ] PHP tracker integrated for conversions
- [ ] GA4 client and tag configured in GTM
- [ ] Facebook CAPI tag configured
- [ ] Google Ads conversion tag configured
- [ ] AdRoll/other platforms configured
- [ ] Events tested in GTM Preview
- [ ] Data appearing in GA4 Real-time
- [ ] Data appearing in Facebook Events Manager

---

## Resources

- [GTM Server-Side Documentation](https://developers.google.com/tag-platform/tag-manager/server-side)
- [GA4 Measurement Protocol](https://developers.google.com/analytics/devguides/collection/protocol/ga4)
- [Facebook Conversions API](https://developers.facebook.com/docs/marketing-api/conversions-api)
- [GTM Server Container on Cloud Run](https://developers.google.com/tag-platform/tag-manager/server-side/cloud-run-setup-guide)
