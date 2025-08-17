# Smart Link Preview

[![CDN](https://img.shields.io/badge/CDN-slp.v4r.net-blue)](https://slp.v4r.net/1.0.0/slp.min.js)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**Smart Link Preview** is a lightweight, buildless, zero-dependency JavaScript library that shows a popup preview when users hover or focus on links.

👉 **Demo & Docs:** [https://slp.v4r.net/](https://slp.v4r.net/)

---

## 🚀 Quick Start

Include via CDN:

```html
<script src="https://slp.v4r.net/1.0.0/slp.min.js" defer></script>
<script>
  document.addEventListener('DOMContentLoaded', function () {
    SmartLinkPreview.init({
      selector: 'a[href^="http"]',
      theme: 'auto',
      prefetchOnHover: true
    });
  });
</script>
