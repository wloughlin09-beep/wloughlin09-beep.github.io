<!DOCTYPE html>
<html lang="en" class="scroll-smooth"><head>
<script data-gemini-client-app-runtime="true" data-bard-client-injected="true">(function() {
  // Rate limit: cap messages per 1000ms window to avoid freezing parent window on infinite log loops
  var MAX_MESSAGES_PER_SEC = 100;
  var windowStart = Date.now();
  var sentCount = 0;
  function postToParent(msg) {
    var now = Date.now();
    if (now - windowStart >= 1000) {
      windowStart = now;
      sentCount = 0;
    }
    if (sentCount >= MAX_MESSAGES_PER_SEC) {
      return;
    }
    sentCount++;
    window.parent.postMessage(msg, '*');
  }

  // 1. Console & Error Interception
  var originalConsoleLog = console.log;
  var originalConsoleWarn = console.warn;
  var originalConsoleError = console.error;

  function stringifyArg(arg) {
    if (arg instanceof Error) {
      return arg.message || String(arg);
    }
    if (typeof arg === 'object' && arg !== null) {
      try {
        return JSON.stringify(arg);
      } catch (e) {
        return '[Circular Object]';
      }
    }
    return String(arg);
  }

  function stringifyArgs(args) {
    var parts = [];
    for (var i = 0; i < args.length; i++) {
      parts.push(stringifyArg(args[i]));
    }
    return parts.join(' ');
  }

  function getErrorDetails(err) {
    if (err instanceof Error) {
      return {
        message: err.message || String(err),
        name: err.name || 'Error',
        stack: err.stack || null
      };
    }
    try {
      return {
        message: typeof err === 'string' ? err : JSON.stringify(err),
        name: 'Error',
        stack: null
      };
    } catch (e) {
      return {
        message: String(err),
        name: 'Error',
        stack: null
      };
    }
  }

  console.log = function() {
    var args = Array.prototype.slice.call(arguments);
    var message = stringifyArgs(args);
    postToParent({
      type: 'log',
      level: 'log',
      message: message,
      timestamp: Date.now()
    });
    if (originalConsoleLog) {
      originalConsoleLog.apply(console, args);
    }
  };

  console.warn = function() {
    var args = Array.prototype.slice.call(arguments);
    var message = stringifyArgs(args);
    postToParent({
      type: 'log',
      level: 'warn',
      message: message,
      timestamp: Date.now()
    });
    if (originalConsoleWarn) {
      originalConsoleWarn.apply(console, args);
    }
  };

  console.error = function() {
    var args = Array.prototype.slice.call(arguments);
    var errArg = null;
    for (var i = 0; i < args.length; i++) {
      if (args[i] instanceof Error || (args[i] && typeof args[i] === 'object' && 'stack' in args[i])) {
        errArg = args[i];
        break;
      }
    }
    var first = args[0];
    var details = getErrorDetails(errArg || first);
    var message = args.length > 1 ? stringifyArgs(args) : details.message;
    postToParent({
      type: 'error',
      source: 'CONSOLE_ERROR',
      message: message,
      name: details.name,
      stack: details.stack,
      timestamp: Date.now()
    });
    if (originalConsoleError) {
      originalConsoleError.apply(console, args);
    }
  };

  window.addEventListener('error', function(event) {
    var details = event.error ? getErrorDetails(event.error) : {
      message: event.message || 'Script error',
      name: 'GlobalError',
      stack: null
    };
    postToParent({
      type: 'error',
      source: 'global',
      message: details.message,
      name: details.name,
      stack: details.stack,
      timestamp: Date.now()
    });
  });

  window.addEventListener('unhandledrejection', function(event) {
    var details = getErrorDetails(event.reason);
    postToParent({
      type: 'error',
      source: 'unhandledrejection',
      message: details.message || 'Unhandled Promise Rejection',
      name: details.name || 'UnhandledRejection',
      stack: details.stack,
      timestamp: Date.now()
    });
  });

  // 2. Prevent Scroll Chaining
(function() {
  if (window.__GEMINI_SCROLL_CHAINING_GUARD_INSTALLED__) {
    return;
  }
  window.__GEMINI_SCROLL_CHAINING_GUARD_INSTALLED__ = true;

  var SCROLL_KEYS = {
    'ArrowUp': 1, 'ArrowDown': 1, 'ArrowLeft': 1, 'ArrowRight': 1,
    ' ': 1, 'Spacebar': 1, 'PageUp': 1, 'PageDown': 1, 'Home': 1, 'End': 1
  };
  var HORIZONTAL_KEYS = { 'ArrowLeft': 1, 'ArrowRight': 1 };
  var SPACE_KEYS = { ' ': 1, 'Spacebar': 1 };
  var INTERACTIVE_SPACE_SELECTOR =
    "button, a, summary, [role='button'], [role='checkbox'], [role='tab'], [role='switch'], [role='menuitem'], [role='option'], [role='radio'], [role='slider']";

  function isTextEntryTarget(target) {
    if (!target) return false;
    var tagName = target.tagName;
    return tagName === 'INPUT' || tagName === 'TEXTAREA' ||
      tagName === 'SELECT' || target.isContentEditable === true;
  }

  function isInteractiveSpaceTarget(target) {
    if (!target) return false;
    var tagName = target.tagName;
    if (tagName === 'BUTTON' || tagName === 'A' || tagName === 'SUMMARY') {
      return true;
    }
    return typeof target.closest === 'function' && Boolean(target.closest(INTERACTIVE_SPACE_SELECTOR));
  }

  function canScroll(node, horizontal) {
    var overflows = horizontal ? node.scrollWidth > node.clientWidth
                               : node.scrollHeight > node.clientHeight;
    if (!overflows) return false;
    var style = window.getComputedStyle(node);
    var overflow = horizontal ? style.overflowX : style.overflowY;
    return overflow === 'auto' || overflow === 'scroll';
  }

  function hasScrollableAncestor(target, horizontal) {
    var node = target;
    while (node && node !== document.documentElement) {
      if (canScroll(node, horizontal)) return true;
      node = node.parentElement;
    }
    return false;
  }

  function rootCanScroll(horizontal) {
    var scroller = document.scrollingElement || document.documentElement;
    if (!scroller) return false;
    return horizontal ? scroller.scrollWidth > window.innerWidth + 1
                      : scroller.scrollHeight > window.innerHeight + 1;
  }

  window.addEventListener('keydown', function(event) {
    if (!SCROLL_KEYS[event.key]) return;
    if (event.defaultPrevented) return;
    if (event.altKey || event.metaKey || event.ctrlKey) return;
    if (isTextEntryTarget(event.target)) return;
    if (SPACE_KEYS[event.key] && isInteractiveSpaceTarget(event.target)) return;

    var horizontal = !!HORIZONTAL_KEYS[event.key];
    if (rootCanScroll(horizontal)) return;
    if (hasScrollableAncestor(event.target, horizontal)) return;

    event.preventDefault();
  }, { passive: false });
})();
})();</script>
<script data-bard-client-injected="true">(function() {
  if (typeof document === 'undefined' || typeof window === 'undefined') {
    return;
  }
  var SCHEME_RE = /^[a-zA-Z][a-zA-Z0-9+.-]*:/;
  var PROTOCOL_RELATIVE_RE = /^\/\/[^/\s\\]/;

  function postBlocked(href) {
    if (window.parent && window.parent !== window) {
      window.parent.postMessage(
        {
          type: 'blockedRelativeNavigation',
          href: typeof href === 'string' ? href.slice(0, 200) : ''
        },
        '*'
      );
    }
  }

  function parseHttpUrl(raw) {
    try {
      var parsed = new URL(raw);
      if (parsed.protocol === 'http:' || parsed.protocol === 'https:') {
        return parsed;
      }
    } catch (err) {}
    return null;
  }

  // SafeContentFrame runs on protocol 'blob:' with origin 'https://<hash>.scf.usercontent.goog'
  // (or on 'https:' under unsafeDocumentWrite), so compare origin regardless of loc.protocol.
  function isSameSandboxOriginHttpUrl(parsed) {
    var loc = window.location;
    return Boolean(loc && loc.origin && loc.origin !== 'null' && parsed.origin === loc.origin);
  }

  function isSameDocumentHashUrl(parsed) {
    var loc = window.location;
    if (!loc || !parsed.hash) {
      return false;
    }
    return (
      parsed.protocol === loc.protocol &&
      parsed.origin === loc.origin &&
      parsed.pathname === loc.pathname &&
      parsed.search === loc.search
    );
  }

  // Action-less forms and href="" resolve to the current blob: URL (plus a query string for GET),
  // which cannot be re-fetched and lands on an error page instead of reloading the preview.
  function isCurrentBlobDocumentUrl(parsed) {
    var loc = window.location;
    if (!loc || loc.protocol !== 'blob:' || parsed.protocol !== 'blob:') {
      return false;
    }
    var currentHref = typeof loc.href === 'string' ? loc.href : '';
    return parsed.href.split(/[?#]/)[0] === currentHref.split(/[?#]/)[0];
  }

  function getExternalBaseUrl() {
    var baseEl = document.querySelector('base[href]');
    if (!baseEl) {
      return null;
    }
    var rawBase = (baseEl.getAttribute('href') || '').trim();
    if (!rawBase) {
      return null;
    }
    var candidate = PROTOCOL_RELATIVE_RE.test(rawBase) ? 'https:' + rawBase : rawBase;
    var parsed = parseHttpUrl(candidate);
    if (!parsed || isSameSandboxOriginHttpUrl(parsed)) {
      return null;
    }
    return parsed;
  }

  function getTargetElement(target) {
    if (!target) {
      return null;
    }
    return target.nodeType === 1 ? target : target.parentElement || null;
  }

  function isPrimaryUnmodifiedClick(event) {
    return (
      (typeof event.button !== 'number' || event.button === 0) &&
      !event.metaKey &&
      !event.ctrlKey &&
      !event.shiftKey &&
      !event.altKey
    );
  }

  function openExternalUrl(url) {
    if (typeof window.open === 'function') {
      window.open(url, '_blank', 'noopener,noreferrer');
    }
  }

  function handleExternalOrSameOriginHttp(event, rawHref, parsed, targetAttr, forceOpenInNewTab) {
    if (isSameDocumentHashUrl(parsed)) {
      return;
    }
    if (isSameSandboxOriginHttpUrl(parsed)) {
      event.preventDefault();
      postBlocked(rawHref);
      return;
    }
    if ((forceOpenInNewTab || targetAttr !== '_blank') && isPrimaryUnmodifiedClick(event)) {
      event.preventDefault();
      openExternalUrl(parsed.href);
    }
  }

  // Bubble phase on window so guest SPA routers and document click listeners that call
  // event.preventDefault() run before this fallback intercepts the navigation.
  window.addEventListener('click', function(event) {
    if (event.defaultPrevented) {
      return;
    }
    var element = getTargetElement(event.target);
    if (!element || typeof element.closest !== 'function') {
      return;
    }
    var anchor = element.closest('a[href], area[href]');
    if (!anchor || anchor.hasAttribute('download')) {
      return;
    }
    var rawHref = (anchor.getAttribute('href') || '').trim();
    // Empty href="" is a cross-document navigation to the current document (or <base href>), so it
    // falls through to the external-base / blocked handling below instead of returning early.
    if (rawHref.charAt(0) === '#') {
      return;
    }
    var targetAttr = (anchor.getAttribute('target') || '').trim().toLowerCase();
    var isBlob = Boolean(window.location && window.location.protocol === 'blob:');

    if (PROTOCOL_RELATIVE_RE.test(rawHref)) {
      var protoUrl = parseHttpUrl('https:' + rawHref);
      if (protoUrl) {
        handleExternalOrSameOriginHttp(event, rawHref, protoUrl, targetAttr, isBlob);
      }
      return;
    }

    if (SCHEME_RE.test(rawHref)) {
      var scheme = rawHref.slice(0, rawHref.indexOf(':') + 1).toLowerCase();
      if (scheme === 'file:') {
        event.preventDefault();
        postBlocked(rawHref);
        return;
      }
      if (scheme !== 'http:' && scheme !== 'https:') {
        return;
      }
      var httpUrl = parseHttpUrl(rawHref);
      if (httpUrl) {
        handleExternalOrSameOriginHttp(event, rawHref, httpUrl, targetAttr, false);
      }
      return;
    }

    var externalBase = getExternalBaseUrl();
    if (externalBase) {
      try {
        var resolvedExternal = new URL(rawHref, externalBase.href);
        if (resolvedExternal.protocol === 'http:' || resolvedExternal.protocol === 'https:') {
          if (targetAttr !== '_blank' && isPrimaryUnmodifiedClick(event)) {
            event.preventDefault();
            openExternalUrl(resolvedExternal.href);
          }
          return;
        }
      } catch (err) {}
    }

    event.preventDefault();
    postBlocked(rawHref);
  });

  // Bubble-phase submit fallback so relative/same-origin/actionless <form> submissions are blocked
  // on browsers without Navigation API and on target="_blank" forms while preserving SPA onSubmit
  // handlers that call event.preventDefault() and in-document method="dialog" forms.
  window.addEventListener('submit', function(event) {
    if (event.defaultPrevented) {
      return;
    }
    var element = getTargetElement(event.target);
    if (!element) {
      return;
    }
    var form =
      element.tagName && element.tagName.toUpperCase() === 'FORM'
        ? element
        : typeof element.closest === 'function'
          ? element.closest('form')
          : null;
    if (!form || typeof form.getAttribute !== 'function') {
      return;
    }
    var submitter = event.submitter;
    var hasSubmitterMethod = Boolean(
      submitter && typeof submitter.hasAttribute === 'function' && submitter.hasAttribute('formmethod')
    );
    var method = (
      (hasSubmitterMethod ? submitter.getAttribute('formmethod') : form.getAttribute('method')) || ''
    )
      .trim()
      .toLowerCase();
    if (method === 'dialog') {
      return;
    }
    var hasSubmitterAction = Boolean(
      submitter && typeof submitter.hasAttribute === 'function' && submitter.hasAttribute('formaction')
    );
    var rawAction = (
      (hasSubmitterAction ? submitter.getAttribute('formaction') : form.getAttribute('action')) || ''
    ).trim();

    if (PROTOCOL_RELATIVE_RE.test(rawAction)) {
      var protoActionUrl = parseHttpUrl('https:' + rawAction);
      if (protoActionUrl && isSameSandboxOriginHttpUrl(protoActionUrl)) {
        event.preventDefault();
        postBlocked(rawAction);
      }
      return;
    }

    if (SCHEME_RE.test(rawAction)) {
      var actionScheme = rawAction.slice(0, rawAction.indexOf(':') + 1).toLowerCase();
      if (actionScheme === 'file:') {
        event.preventDefault();
        postBlocked(rawAction);
        return;
      }
      if (actionScheme !== 'http:' && actionScheme !== 'https:') {
        return;
      }
      var httpActionUrl = parseHttpUrl(rawAction);
      if (httpActionUrl && isSameSandboxOriginHttpUrl(httpActionUrl)) {
        event.preventDefault();
        postBlocked(rawAction);
      }
      return;
    }

    var externalBase = getExternalBaseUrl();
    if (externalBase) {
      try {
        var resolvedAction = new URL(rawAction, externalBase.href);
        if (
          (resolvedAction.protocol === 'http:' || resolvedAction.protocol === 'https:') &&
          !isSameSandboxOriginHttpUrl(resolvedAction)
        ) {
          return;
        }
      } catch (err) {}
    }

    event.preventDefault();
    postBlocked(rawAction);
  });

  // Defense-in-depth for cross-document relative navigations that bypass click/submit (for example
  // programmatic form.submit() or clicks whose propagation was stopped without preventDefault).
  if (window.navigation && typeof window.navigation.addEventListener === 'function') {
    window.navigation.addEventListener('navigate', function(event) {
      if (
        event.defaultPrevented ||
        !event.cancelable ||
        event.hashChange ||
        event.downloadRequest ||
        event.navigationType === 'reload'
      ) {
        return;
      }
      var dest = event.destination;
      if (!dest || dest.sameDocument) {
        return;
      }
      var destUrl = typeof dest.url === 'string' ? dest.url.trim() : '';
      var isBlockedDest = false;
      if (!destUrl || destUrl === 'about:blank' || destUrl === 'about:blank#blocked') {
        isBlockedDest = true;
      } else {
        try {
          var parsedDest = new URL(destUrl);
          if (
            parsedDest.protocol === 'file:' ||
            ((parsedDest.protocol === 'http:' || parsedDest.protocol === 'https:') &&
              isSameSandboxOriginHttpUrl(parsedDest)) ||
            isCurrentBlobDocumentUrl(parsedDest)
          ) {
            isBlockedDest = true;
          }
        } catch (err) {
          isBlockedDest = true;
        }
      }
      if (!isBlockedDest) {
        return;
      }
      event.preventDefault();
      var sourceEl = event.sourceElement;
      var reportedHref = '';
      if (sourceEl && typeof sourceEl.getAttribute === 'function') {
        reportedHref = (
          sourceEl.getAttribute('formaction') ||
          sourceEl.getAttribute('href') ||
          sourceEl.getAttribute('action') ||
          ''
        ).trim();
        if (!reportedHref && sourceEl.form && typeof sourceEl.form.getAttribute === 'function') {
          reportedHref = (sourceEl.form.getAttribute('action') || '').trim();
        }
      }
      if (
        !reportedHref &&
        destUrl &&
        destUrl.charAt(0) !== ':' &&
        destUrl.indexOf('blob:') !== 0 &&
        destUrl !== 'about:blank' &&
        destUrl !== 'about:blank#blocked'
      ) {
        reportedHref = destUrl;
      }
      postBlocked(reportedHref);
    });
  }
})();</script>
<script data-bard-client-injected="true" data-gemini-inline-edit="true">(function() {
  if (typeof document === 'undefined' || typeof window === 'undefined') {
    return;
  }
  document.addEventListener('input', function(event) {
    var target = event.target;
    if (
      target &&
      (target.isContentEditable === true ||
        (typeof target.hasAttribute === 'function' && target.hasAttribute('contenteditable')))
    ) {
      if (!document.documentElement) {
        return;
      }
      var clonedDoc = document.cloneNode(true);
      var injectedScripts = clonedDoc.querySelectorAll('[data-bard-client-injected="true"]');
      for (var i = 0; i < injectedScripts.length; i++) {
        if (injectedScripts[i].parentNode) {
          injectedScripts[i].parentNode.removeChild(injectedScripts[i]);
        }
      }
      window.parent.postMessage(
        {
          type: 'inlineEdit',
          html: '<!DOCTYPE html>\n' + clonedDoc.documentElement.outerHTML
        },
        '*'
      );
    }
  });
})();</script>
<script data-bard-client-injected="true">(function() {
  if (typeof document === 'undefined' || typeof window === 'undefined') {
    return;
  }
  var OVERLAY_SELECTOR =
    'dialog[open], [role="dialog"], [role="alertdialog"], [role="menu"], [role="listbox"], [role="combobox"][aria-expanded="true"]';

  function isVisibleOverlay(element) {
    if (element.closest('[hidden], [aria-hidden="true"], [inert]')) {
      return false;
    }
    if (window.getComputedStyle(element).visibility === 'hidden') {
      return false;
    }
    for (var cur = element; cur; cur = cur.parentElement) {
      if (window.getComputedStyle(cur).display === 'none') {
        return false;
      }
    }
    return true;
  }

  function hasOpenOverlay() {
    var candidates = document.querySelectorAll(OVERLAY_SELECTOR);
    for (var i = 0; i < candidates.length; i++) {
      if (isVisibleOverlay(candidates[i])) {
        return true;
      }
    }
    try {
      if (document.querySelector('[popover]:popover-open')) {
        return true;
      }
    } catch (err) {}
    return false;
  }

  function isNonEmptySearchInput(target) {
    return Boolean(target) &&
      target.tagName === 'INPUT' &&
      typeof target.type === 'string' &&
      target.type.toLowerCase() === 'search' &&
      typeof target.value === 'string' &&
      target.value.length > 0;
  }

  function hasTextSelection() {
    var selection = typeof window.getSelection === 'function' ? window.getSelection() : null;
    return Boolean(selection) && !selection.isCollapsed && String(selection.toString()).trim().length > 0;
  }

  function isPlainEscape(event) {
    return event.key === 'Escape' &&
      !event.altKey && !event.ctrlKey && !event.metaKey && !event.shiftKey &&
      !event.isComposing && !event.repeat && event.keyCode !== 229;
  }

  var blockedOnCapture = false;
  window.addEventListener('keydown', function(event) {
    if (event.key === 'Escape') {
      blockedOnCapture =
        hasOpenOverlay() || isNonEmptySearchInput(event.target) || hasTextSelection();
    }
  }, { capture: true });

  window.addEventListener('keydown', function(event) {
    if (!isPlainEscape(event) || event.defaultPrevented || blockedOnCapture) {
      return;
    }
    setTimeout(function() {
      if (event.defaultPrevented) {
        return;
      }
      if (window.parent && window.parent !== window) {
        window.parent.postMessage({ type: 'escapeKey' }, '*');
      }
    }, 0);
  });
})();</script>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Bridget Houghton — Investment Data Analyst</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js"></script>
  <style>
    :root {
      --bg-forest: #0b1611;
      --bg-surface: #112019;
      --bg-elevated: #172b21;
      --border-subtle: #233c30;
      --accent-gold: #cbb07a;
      --text-primary: #f2efe9;
      --text-secondary: #a2b3a8;
    }

    body {
      background-color: var(--bg-forest);
      color: var(--text-primary);
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    }

    .font-editorial {
      font-family: Georgia, 'Times New Roman', serif;
    }

    .card {
      background-color: var(--bg-surface);
      border: 1px solid var(--border-subtle);
      transition: border-color 0.2s ease, background-color 0.2s ease;
    }

    .card:hover {
      border-color: rgba(203, 176, 122, 0.45);
    }

    .btn-primary {
      background-color: var(--accent-gold);
      color: #0b1611;
      transition: opacity 0.15s ease;
    }

    .btn-primary:hover {
      opacity: 0.9;
    }

    .btn-secondary {
      background-color: var(--bg-elevated);
      border: 1px solid var(--border-subtle);
      color: var(--text-primary);
      transition: border-color 0.2s ease;
    }

    .btn-secondary:hover {
      border-color: var(--accent-gold);
    }
  </style>
<style>*, ::before, ::after{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }::backdrop{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }/* ! tailwindcss v3.4.17 | MIT License | https://tailwindcss.com */*,::after,::before{box-sizing:border-box;border-width:0;border-style:solid;border-color:#e5e7eb}::after,::before{--tw-content:''}:host,html{line-height:1.5;-webkit-text-size-adjust:100%;-moz-tab-size:4;tab-size:4;font-family:ui-sans-serif, system-ui, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji";font-feature-settings:normal;font-variation-settings:normal;-webkit-tap-highlight-color:transparent}body{margin:0;line-height:inherit}hr{height:0;color:inherit;border-top-width:1px}abbr:where([title]){-webkit-text-decoration:underline dotted;text-decoration:underline dotted}h1,h2,h3,h4,h5,h6{font-size:inherit;font-weight:inherit}a{color:inherit;text-decoration:inherit}b,strong{font-weight:bolder}code,kbd,pre,samp{font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;font-feature-settings:normal;font-variation-settings:normal;font-size:1em}small{font-size:80%}sub,sup{font-size:75%;line-height:0;position:relative;vertical-align:baseline}sub{bottom:-.25em}sup{top:-.5em}table{text-indent:0;border-color:inherit;border-collapse:collapse}button,input,optgroup,select,textarea{font-family:inherit;font-feature-settings:inherit;font-variation-settings:inherit;font-size:100%;font-weight:inherit;line-height:inherit;letter-spacing:inherit;color:inherit;margin:0;padding:0}button,select{text-transform:none}button,input:where([type=button]),input:where([type=reset]),input:where([type=submit]){-webkit-appearance:button;background-color:transparent;background-image:none}:-moz-focusring{outline:auto}:-moz-ui-invalid{box-shadow:none}progress{vertical-align:baseline}::-webkit-inner-spin-button,::-webkit-outer-spin-button{height:auto}[type=search]{-webkit-appearance:textfield;outline-offset:-2px}::-webkit-search-decoration{-webkit-appearance:none}::-webkit-file-upload-button{-webkit-appearance:button;font:inherit}summary{display:list-item}blockquote,dd,dl,figure,h1,h2,h3,h4,h5,h6,hr,p,pre{margin:0}fieldset{margin:0;padding:0}legend{padding:0}menu,ol,ul{list-style:none;margin:0;padding:0}dialog{padding:0}textarea{resize:vertical}input::placeholder,textarea::placeholder{opacity:1;color:#9ca3af}[role=button],button{cursor:pointer}:disabled{cursor:default}audio,canvas,embed,iframe,img,object,svg,video{display:block;vertical-align:middle}img,video{max-width:100%;height:auto}[hidden]:where(:not([hidden=until-found])){display:none}.pointer-events-none{pointer-events:none}.fixed{position:fixed}.sticky{position:sticky}.inset-0{inset:0px}.bottom-5{bottom:1.25rem}.left-1\/2{left:50%}.top-0{top:0px}.z-30{z-index:30}.z-50{z-index:50}.mx-auto{margin-left:auto;margin-right:auto}.mb-1{margin-bottom:0.25rem}.mb-3{margin-bottom:0.75rem}.mb-6{margin-bottom:1.5rem}.ml-3{margin-left:0.75rem}.mt-0\.5{margin-top:0.125rem}.mt-1{margin-top:0.25rem}.mt-12{margin-top:3rem}.mt-14{margin-top:3.5rem}.mt-16{margin-top:4rem}.mt-3{margin-top:0.75rem}.mt-5{margin-top:1.25rem}.mt-6{margin-top:1.5rem}.mt-7{margin-top:1.75rem}.mt-1\.5{margin-top:0.375rem}.block{display:block}.flex{display:flex}.inline-flex{display:inline-flex}.grid{display:grid}.hidden{display:none}.h-3\.5{height:0.875rem}.h-4{height:1rem}.h-5{height:1.25rem}.h-7{height:1.75rem}.h-full{height:100%}.min-h-screen{min-height:100vh}.w-3\.5{width:0.875rem}.w-4{width:1rem}.w-5{width:1.25rem}.w-7{width:1.75rem}.w-full{width:100%}.min-w-0{min-width:0px}.max-w-3xl{max-width:48rem}.max-w-md{max-width:28rem}.max-w-xl{max-width:36rem}.flex-1{flex:1 1 0%}.shrink-0{flex-shrink:0}.-translate-x-1\/2{--tw-translate-x:-50%;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.translate-y-4{--tw-translate-y:1rem;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}.flex-col{flex-direction:column}.flex-wrap{flex-wrap:wrap}.items-start{align-items:flex-start}.items-center{align-items:center}.justify-end{justify-content:flex-end}.justify-center{justify-content:center}.justify-between{justify-content:space-between}.gap-1\.5{gap:0.375rem}.gap-2{gap:0.5rem}.gap-2\.5{gap:0.625rem}.gap-3{gap:0.75rem}.gap-4{gap:1rem}.gap-5{gap:1.25rem}.gap-6{gap:1.5rem}.gap-1{gap:0.25rem}.space-y-3 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.75rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.75rem * var(--tw-space-y-reverse))}.space-y-4 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1rem * var(--tw-space-y-reverse))}.self-start{align-self:flex-start}.overflow-y-auto{overflow-y:auto}.scroll-smooth{scroll-behavior:smooth}.truncate{overflow:hidden;text-overflow:ellipsis;white-space:nowrap}.rounded-lg{border-radius:0.5rem}.rounded-md{border-radius:0.375rem}.rounded-xl{border-radius:0.75rem}.border{border-width:1px}.border-b{border-bottom-width:1px}.border-l{border-left-width:1px}.border-t{border-top-width:1px}.border-\[\#233c30\]{--tw-border-opacity:1;border-color:rgb(35 60 48 / var(--tw-border-opacity, 1))}.border-\[\#cbb07a\]\/50{border-color:rgb(203 176 122 / 0.5)}.bg-\[\#0b1611\]{--tw-bg-opacity:1;background-color:rgb(11 22 17 / var(--tw-bg-opacity, 1))}.bg-\[\#0b1611\]\/90{background-color:rgb(11 22 17 / 0.9)}.bg-\[\#112019\]{--tw-bg-opacity:1;background-color:rgb(17 32 25 / var(--tw-bg-opacity, 1))}.bg-\[\#172b21\]{--tw-bg-opacity:1;background-color:rgb(23 43 33 / var(--tw-bg-opacity, 1))}.bg-black\/65{background-color:rgb(0 0 0 / 0.65)}.bg-black\/75{background-color:rgb(0 0 0 / 0.75)}.bg-\[\#cbb07a\]{--tw-bg-opacity:1;background-color:rgb(203 176 122 / var(--tw-bg-opacity, 1))}.p-1{padding:0.25rem}.p-4{padding:1rem}.p-5{padding:1.25rem}.p-6{padding:1.5rem}.px-2\.5{padding-left:0.625rem;padding-right:0.625rem}.px-3{padding-left:0.75rem;padding-right:0.75rem}.px-3\.5{padding-left:0.875rem;padding-right:0.875rem}.px-4{padding-left:1rem;padding-right:1rem}.px-5{padding-left:1.25rem;padding-right:1.25rem}.py-1{padding-top:0.25rem;padding-bottom:0.25rem}.py-1\.5{padding-top:0.375rem;padding-bottom:0.375rem}.py-2{padding-top:0.5rem;padding-bottom:0.5rem}.py-2\.5{padding-top:0.625rem;padding-bottom:0.625rem}.py-3{padding-top:0.75rem;padding-bottom:0.75rem}.py-3\.5{padding-top:0.875rem;padding-bottom:0.875rem}.py-4{padding-top:1rem;padding-bottom:1rem}.pb-12{padding-bottom:3rem}.pb-20{padding-bottom:5rem}.pt-12{padding-top:3rem}.pt-3{padding-top:0.75rem}.pt-6{padding-top:1.5rem}.text-2xl{font-size:1.5rem;line-height:2rem}.text-3xl{font-size:1.875rem;line-height:2.25rem}.text-base{font-size:1rem;line-height:1.5rem}.text-lg{font-size:1.125rem;line-height:1.75rem}.text-sm{font-size:0.875rem;line-height:1.25rem}.text-xl{font-size:1.25rem;line-height:1.75rem}.text-xs{font-size:0.75rem;line-height:1rem}.text-\[11px\]{font-size:11px}.font-medium{font-weight:500}.font-semibold{font-weight:600}.uppercase{text-transform:uppercase}.leading-relaxed{line-height:1.625}.tracking-tight{letter-spacing:-0.025em}.tracking-wider{letter-spacing:0.05em}.tracking-widest{letter-spacing:0.1em}.text-\[\#7d8f83\]{--tw-text-opacity:1;color:rgb(125 143 131 / var(--tw-text-opacity, 1))}.text-\[\#a2b3a8\]{--tw-text-opacity:1;color:rgb(162 179 168 / var(--tw-text-opacity, 1))}.text-\[\#cbb07a\]{--tw-text-opacity:1;color:rgb(203 176 122 / var(--tw-text-opacity, 1))}.text-\[\#d2d9d4\]{--tw-text-opacity:1;color:rgb(210 217 212 / var(--tw-text-opacity, 1))}.text-\[\#f2efe9\]{--tw-text-opacity:1;color:rgb(242 239 233 / var(--tw-text-opacity, 1))}.text-\[\#0b1611\]{--tw-text-opacity:1;color:rgb(11 22 17 / var(--tw-text-opacity, 1))}.antialiased{-webkit-font-smoothing:antialiased;-moz-osx-font-smoothing:grayscale}.placeholder-\[\#5e7266\]::placeholder{--tw-placeholder-opacity:1;color:rgb(94 114 102 / var(--tw-placeholder-opacity, 1))}.opacity-0{opacity:0}.shadow-2xl{--tw-shadow:0 25px 50px -12px rgb(0 0 0 / 0.25);--tw-shadow-colored:0 25px 50px -12px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-xl{--tw-shadow:0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 20px 25px -5px var(--tw-shadow-color), 0 8px 10px -6px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.backdrop-blur-md{--tw-backdrop-blur:blur(12px);-webkit-backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia);backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia)}.backdrop-blur-sm{--tw-backdrop-blur:blur(4px);-webkit-backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia);backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia)}.transition-all{transition-property:all;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.transition-colors{transition-property:color, background-color, border-color, fill, stroke, -webkit-text-decoration-color;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, -webkit-text-decoration-color;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.duration-200{transition-duration:200ms}.selection\:bg-\[\#cbb07a\]\/25 *::selection{background-color:rgb(203 176 122 / 0.25)}.selection\:text-\[\#f2efe9\] *::selection{--tw-text-opacity:1;color:rgb(242 239 233 / var(--tw-text-opacity, 1))}.selection\:bg-\[\#cbb07a\]\/25::selection{background-color:rgb(203 176 122 / 0.25)}.selection\:text-\[\#f2efe9\]::selection{--tw-text-opacity:1;color:rgb(242 239 233 / var(--tw-text-opacity, 1))}.hover\:border-\[\#cbb07a\]\/60:hover{border-color:rgb(203 176 122 / 0.6)}.hover\:border-\[\#cbb07a\]\/50:hover{border-color:rgb(203 176 122 / 0.5)}.hover\:bg-\[\#172b21\]:hover{--tw-bg-opacity:1;background-color:rgb(23 43 33 / var(--tw-bg-opacity, 1))}.hover\:text-\[\#cbb07a\]:hover{--tw-text-opacity:1;color:rgb(203 176 122 / var(--tw-text-opacity, 1))}.hover\:text-\[\#f2efe9\]:hover{--tw-text-opacity:1;color:rgb(242 239 233 / var(--tw-text-opacity, 1))}.hover\:underline:hover{-webkit-text-decoration-line:underline;text-decoration-line:underline}.focus\:border-\[\#cbb07a\]:focus{--tw-border-opacity:1;border-color:rgb(203 176 122 / var(--tw-border-opacity, 1))}.focus\:outline-none:focus{outline:2px solid transparent;outline-offset:2px}@media (min-width: 640px){.sm\:col-span-2{grid-column:span 2 / span 2}.sm\:grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}.sm\:grid-cols-3{grid-template-columns:repeat(3, minmax(0, 1fr))}.sm\:flex-row{flex-direction:row}.sm\:items-center{align-items:center}.sm\:justify-between{justify-content:space-between}.sm\:pt-16{padding-top:4rem}.sm\:text-5xl{font-size:3rem;line-height:1}.sm\:text-base{font-size:1rem;line-height:1.5rem}.sm\:text-lg{font-size:1.125rem;line-height:1.75rem}}@media (min-width: 768px){.md\:col-span-2{grid-column:span 2 / span 2}.md\:col-span-3{grid-column:span 3 / span 3}.md\:grid-cols-5{grid-template-columns:repeat(5, minmax(0, 1fr))}}@media (min-width: 1024px){.lg\:grid-cols-3{grid-template-columns:repeat(3, minmax(0, 1fr))}}</style></head>
<body class="min-h-screen antialiased selection:bg-[#cbb07a]/25 selection:text-[#f2efe9]">

  <!-- Navigation -->
  <header class="sticky top-0 z-30 border-b border-[#233c30] bg-[#0b1611]/90 backdrop-blur-md">
    <div class="mx-auto flex max-w-3xl items-center justify-between px-5 py-3.5">
      <a href="#top" class="flex items-center gap-2.5 text-sm font-medium text-[#f2efe9] hover:text-[#cbb07a] transition-colors">
        <span id="nav-monogram" class="flex h-7 w-7 items-center justify-center rounded-md border border-[#cbb07a]/50 bg-[#172b21] font-editorial text-xs font-semibold text-[#cbb07a]">BH</span>
        <span id="nav-brand" class="font-semibold tracking-tight">Bridget Houghton</span>
      </a>

      <nav class="flex items-center gap-5 text-sm text-[#a2b3a8]">
        <a href="#about" class="hover:text-[#f2efe9] transition-colors">About</a>
        <a href="#projects" class="hover:text-[#f2efe9] transition-colors">Projects</a>
        <a href="#contact" class="hover:text-[#f2efe9] transition-colors">Contact</a>
        <button id="open-editor-btn" type="button" class="inline-flex items-center gap-1.5 rounded-lg border border-[#233c30] bg-[#112019] px-2.5 py-1 text-xs font-medium text-[#cbb07a] hover:border-[#cbb07a]/60 transition-colors">
          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="sliders-horizontal" class="lucide lucide-sliders-horizontal h-3.5 w-3.5"><line x1="21" x2="14" y1="4" y2="4"></line><line x1="10" x2="3" y1="4" y2="4"></line><line x1="21" x2="12" y1="12" y2="12"></line><line x1="8" x2="3" y1="12" y2="12"></line><line x1="21" x2="16" y1="20" y2="20"></line><line x1="12" x2="3" y1="20" y2="20"></line><line x1="14" x2="14" y1="2" y2="6"></line><line x1="8" x2="8" y1="10" y2="14"></line><line x1="16" x2="16" y1="18" y2="22"></line></svg>
          <span>Customize</span>
        </button>
      </nav>
    </div>
  </header>

  <main id="top" class="mx-auto max-w-3xl px-5 pb-20 pt-12 sm:pt-16">

    <!-- Hero Section -->
    <section class="border-b border-[#233c30] pb-12">
      <h1 id="hero-name" class="font-editorial text-3xl sm:text-5xl font-semibold tracking-tight text-[#f2efe9]">Bridget Houghton</h1>
      <p id="hero-tagline" class="mt-3 text-base sm:text-lg text-[#a2b3a8] max-w-xl leading-relaxed">Investment Data Analyst</p>

      <div class="mt-7 flex flex-wrap items-center gap-3">
        <a href="#projects" class="btn-primary inline-flex items-center gap-2 rounded-lg px-4 py-2.5 text-sm font-semibold">
          <span>View Projects</span>
          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="arrow-down" class="lucide lucide-arrow-down h-4 w-4"><path d="M12 5v14"></path><path d="m19 12-7 7-7-7"></path></svg>
        </a>
        <a href="#contact" class="btn-secondary inline-flex items-center gap-2 rounded-lg px-4 py-2.5 text-sm font-medium">
          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="mail" class="lucide lucide-mail h-4 w-4 text-[#cbb07a]"><rect width="20" height="16" x="2" y="4" rx="2"></rect><path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7"></path></svg>
          <span>Get in Touch</span>
        </a>
      </div>
    </section>

    <!-- About Section -->
    <section id="about" class="mt-12 grid gap-6 sm:grid-cols-3">
      <div class="sm:col-span-2">
        <h2 class="text-xs font-semibold uppercase tracking-widest text-[#cbb07a]">About</h2>
        <p id="about-bio" class="mt-3 text-sm sm:text-base leading-relaxed text-[#d2d9d4]">Write a concise introduction about your background, what you focus on, and the kind of work you enjoy. Keep it clear and direct so visitors immediately understand what you do.</p>
        <div id="about-tags" class="mt-5 flex flex-wrap gap-2"><span class="rounded-md border border-[#233c30] bg-[#112019] px-2.5 py-1 text-xs text-[#a2b3a8]">Investment Analytics</span><span class="rounded-md border border-[#233c30] bg-[#112019] px-2.5 py-1 text-xs text-[#a2b3a8]">Financial Modeling</span><span class="rounded-md border border-[#233c30] bg-[#112019] px-2.5 py-1 text-xs text-[#a2b3a8]">Data Pipelines</span><span class="rounded-md border border-[#233c30] bg-[#112019] px-2.5 py-1 text-xs text-[#a2b3a8]">Python &amp; SQL</span></div>
      </div>

      <aside class="card rounded-xl p-5 space-y-4 text-sm self-start">
        <div>
          <p class="text-xs text-[#a2b3a8]">Location</p>
          <p id="desk-location" class="mt-0.5 font-medium text-[#f2efe9]">Your City, State</p>
        </div>
        <div class="border-t border-[#233c30] pt-3">
          <p class="text-xs text-[#a2b3a8]">Current Focus</p>
          <p id="desk-focus" class="mt-0.5 text-[#f2efe9]">Investment data &amp; portfolio analytics</p>
        </div>
        <div class="border-t border-[#233c30] pt-3">
          <p class="text-xs text-[#a2b3a8]">Currently Reading</p>
          <p id="desk-reading" class="mt-0.5 font-editorial text-[#f2efe9]">The Overstory — R. Powers</p>
        </div>
      </aside>
    </section>

    <!-- Projects Section -->
    <section id="projects" class="mt-14">
      <div class="mb-6 flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">
        <div>
          <h2 class="text-xs font-semibold uppercase tracking-widest text-[#cbb07a]">Selected Work</h2>
          <p class="font-editorial mt-1 text-2xl font-semibold text-[#f2efe9]">Projects</p>
        </div>
        <div id="project-filters" class="flex flex-wrap gap-1.5" role="tablist" aria-label="Filter projects"><button type="button" class="rounded-lg bg-[#cbb07a] px-3 py-1 text-xs font-semibold text-[#0b1611]">All</button><button type="button" class="rounded-lg border border-[#233c30] bg-[#112019] px-3 py-1 text-xs font-medium text-[#a2b3a8] hover:border-[#cbb07a]/50 hover:text-[#f2efe9]">Featured</button><button type="button" class="rounded-lg border border-[#233c30] bg-[#112019] px-3 py-1 text-xs font-medium text-[#a2b3a8] hover:border-[#cbb07a]/50 hover:text-[#f2efe9]">Writing</button><button type="button" class="rounded-lg border border-[#233c30] bg-[#112019] px-3 py-1 text-xs font-medium text-[#a2b3a8] hover:border-[#cbb07a]/50 hover:text-[#f2efe9]">Code</button></div>
      </div>

      <div id="projects-grid" class="grid gap-4 sm:grid-cols-2 lg:grid-cols-3"><article class="card flex flex-col justify-between rounded-xl p-5"><div><span class="text-[11px] font-medium uppercase tracking-wider text-[#cbb07a]">Featured</span><h3 class="font-editorial mt-1.5 text-lg font-semibold text-[#f2efe9]">Project One</h3><p class="mt-1.5 text-sm leading-relaxed text-[#a2b3a8]">A concise summary of a key project, its purpose, and the outcome.</p></div><div class="mt-5 flex items-center justify-between border-t border-[#233c30] pt-3"><button type="button" class="text-xs font-medium text-[#cbb07a] hover:underline">Details</button><a href="https://github.com" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1 text-xs text-[#a2b3a8] hover:text-[#f2efe9]"><span>Open</span><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="arrow-up-right" class="lucide lucide-arrow-up-right h-3.5 w-3.5"><path d="M7 7h10v10"></path><path d="M7 17 17 7"></path></svg></a></div></article><article class="card flex flex-col justify-between rounded-xl p-5"><div><span class="text-[11px] font-medium uppercase tracking-wider text-[#cbb07a]">Writing</span><h3 class="font-editorial mt-1.5 text-lg font-semibold text-[#f2efe9]">Essays &amp; Research</h3><p class="mt-1.5 text-sm leading-relaxed text-[#a2b3a8]">Long-form notes on software craft, design systems, and reading.</p></div><div class="mt-5 flex items-center justify-between border-t border-[#233c30] pt-3"><button type="button" class="text-xs font-medium text-[#cbb07a] hover:underline">Details</button><a href="https://substack.com" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1 text-xs text-[#a2b3a8] hover:text-[#f2efe9]"><span>Open</span><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="arrow-up-right" class="lucide lucide-arrow-up-right h-3.5 w-3.5"><path d="M7 7h10v10"></path><path d="M7 17 17 7"></path></svg></a></div></article><article class="card flex flex-col justify-between rounded-xl p-5"><div><span class="text-[11px] font-medium uppercase tracking-wider text-[#cbb07a]">Code</span><h3 class="font-editorial mt-1.5 text-lg font-semibold text-[#f2efe9]">Open Source Utility</h3><p class="mt-1.5 text-sm leading-relaxed text-[#a2b3a8]">A lightweight developer tool or library maintained on GitHub.</p></div><div class="mt-5 flex items-center justify-between border-t border-[#233c30] pt-3"><button type="button" class="text-xs font-medium text-[#cbb07a] hover:underline">Details</button><a href="https://github.com" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1 text-xs text-[#a2b3a8] hover:text-[#f2efe9]"><span>Open</span><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="arrow-up-right" class="lucide lucide-arrow-up-right h-3.5 w-3.5"><path d="M7 7h10v10"></path><path d="M7 17 17 7"></path></svg></a></div></article></div>
    </section>

    <!-- Contact & Links Section -->
    <section id="contact" class="mt-14 grid gap-6 md:grid-cols-5">
      <div class="md:col-span-3 space-y-4">
        <div>
          <h2 class="text-xs font-semibold uppercase tracking-widest text-[#cbb07a]">Connect</h2>
          <p class="font-editorial mt-1 text-2xl font-semibold text-[#f2efe9]">Links &amp; Contact</p>
        </div>

        <div id="social-links-list" class="grid gap-2.5 sm:grid-cols-2"><a href="https://github.com" target="_blank" rel="noopener noreferrer" class="card flex items-center justify-between rounded-xl px-3.5 py-3 hover:bg-[#172b21]">
          <div class="flex items-center gap-3 min-w-0">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="github" class="lucide lucide-github h-4 w-4 shrink-0 text-[#cbb07a]"><path d="M15 22v-4a4.8 4.8 0 0 0-1-3.5c3 0 6-2 6-5.5.08-1.25-.27-2.48-1-3.5.28-1.15.28-2.35 0-3.5 0 0-1 0-3 1.5-2.64-.5-5.36-.5-8 0C6 2 5 2 5 2c-.3 1.15-.3 2.35 0 3.5A5.403 5.403 0 0 0 4 9c0 3.5 3 5.5 6 5.5-.39.49-.68 1.05-.85 1.65-.17.6-.22 1.23-.15 1.85v4"></path><path d="M9 18c-4.51 2-5-2-7-2"></path></svg>
            <div class="min-w-0">
              <p class="text-sm font-medium text-[#f2efe9]">GitHub</p>
              <p class="truncate text-xs text-[#a2b3a8]">@yourhandle</p>
            </div>
          </div>
          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="arrow-up-right" class="lucide lucide-arrow-up-right h-3.5 w-3.5 shrink-0 text-[#a2b3a8]"><path d="M7 7h10v10"></path><path d="M7 17 17 7"></path></svg>
        </a><a href="https://linkedin.com" target="_blank" rel="noopener noreferrer" class="card flex items-center justify-between rounded-xl px-3.5 py-3 hover:bg-[#172b21]">
          <div class="flex items-center gap-3 min-w-0">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="linkedin" class="lucide lucide-linkedin h-4 w-4 shrink-0 text-[#cbb07a]"><path d="M16 8a6 6 0 0 1 6 6v7h-4v-7a2 2 0 0 0-2-2 2 2 0 0 0-2 2v7h-4v-7a6 6 0 0 1 6-6z"></path><rect width="4" height="12" x="2" y="9"></rect><circle cx="4" cy="4" r="2"></circle></svg>
            <div class="min-w-0">
              <p class="text-sm font-medium text-[#f2efe9]">LinkedIn</p>
              <p class="truncate text-xs text-[#a2b3a8]">in/yourname</p>
            </div>
          </div>
          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="arrow-up-right" class="lucide lucide-arrow-up-right h-3.5 w-3.5 shrink-0 text-[#a2b3a8]"><path d="M7 7h10v10"></path><path d="M7 17 17 7"></path></svg>
        </a><a href="https://substack.com" target="_blank" rel="noopener noreferrer" class="card flex items-center justify-between rounded-xl px-3.5 py-3 hover:bg-[#172b21]">
          <div class="flex items-center gap-3 min-w-0">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="book-open" class="lucide lucide-book-open h-4 w-4 shrink-0 text-[#cbb07a]"><path d="M12 7v14"></path><path d="M3 18a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1h5a4 4 0 0 1 4 4 4 4 0 0 1 4-4h5a1 1 0 0 1 1 1v13a1 1 0 0 1-1 1h-6a3 3 0 0 0-3 3 3 3 0 0 0-3-3z"></path></svg>
            <div class="min-w-0">
              <p class="text-sm font-medium text-[#f2efe9]">Writing</p>
              <p class="truncate text-xs text-[#a2b3a8]">Essays &amp; Notes</p>
            </div>
          </div>
          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="arrow-up-right" class="lucide lucide-arrow-up-right h-3.5 w-3.5 shrink-0 text-[#a2b3a8]"><path d="M7 7h10v10"></path><path d="M7 17 17 7"></path></svg>
        </a><a href="https://github.com" target="_blank" rel="noopener noreferrer" class="card flex items-center justify-between rounded-xl px-3.5 py-3 hover:bg-[#172b21]">
          <div class="flex items-center gap-3 min-w-0">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="file-text" class="lucide lucide-file-text h-4 w-4 shrink-0 text-[#cbb07a]"><path d="M15 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7Z"></path><path d="M14 2v4a2 2 0 0 0 2 2h4"></path><path d="M10 9H8"></path><path d="M16 13H8"></path><path d="M16 17H8"></path></svg>
            <div class="min-w-0">
              <p class="text-sm font-medium text-[#f2efe9]">Resume / CV</p>
              <p class="truncate text-xs text-[#a2b3a8]">PDF or Link</p>
            </div>
          </div>
          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="arrow-up-right" class="lucide lucide-arrow-up-right h-3.5 w-3.5 shrink-0 text-[#a2b3a8]"><path d="M7 7h10v10"></path><path d="M7 17 17 7"></path></svg>
        </a></div>

        <div class="card flex items-center justify-between rounded-xl px-4 py-3">
          <div class="min-w-0">
            <p class="text-xs text-[#a2b3a8]">Email</p>
            <p id="contact-email-display" class="truncate text-sm font-medium text-[#f2efe9]">you@example.com</p>
          </div>
          <button id="copy-email-btn" type="button" class="btn-secondary ml-3 inline-flex shrink-0 items-center gap-1.5 rounded-lg px-3 py-1.5 text-xs font-medium">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="copy" class="lucide lucide-copy h-3.5 w-3.5 text-[#cbb07a]"><rect width="14" height="14" x="8" y="8" rx="2" ry="2"></rect><path d="M4 16c-1.1 0-2-.9-2-2V4c0-1.1.9-2 2-2h10c1.1 0 2 .9 2 2"></path></svg>
            <span>Copy</span>
          </button>
        </div>
      </div>

      <!-- Contact Form -->
      <div class="card rounded-xl p-5 md:col-span-2">
        <h3 class="font-editorial text-lg font-semibold text-[#f2efe9] mb-3">Send a Message</h3>
        <form id="contact-form" class="space-y-3" novalidate="">
          <div>
            <label for="note-name" class="block text-xs text-[#a2b3a8] mb-1">Name</label>
            <input id="note-name" type="text" required="" placeholder="Your name" class="w-full rounded-lg border border-[#233c30] bg-[#0b1611] px-3 py-2 text-sm text-[#f2efe9] placeholder-[#5e7266] focus:border-[#cbb07a] focus:outline-none">
          </div>
          <div>
            <label for="note-email" class="block text-xs text-[#a2b3a8] mb-1">Email</label>
            <input id="note-email" type="email" required="" placeholder="you@domain.com" class="w-full rounded-lg border border-[#233c30] bg-[#0b1611] px-3 py-2 text-sm text-[#f2efe9] placeholder-[#5e7266] focus:border-[#cbb07a] focus:outline-none">
          </div>
          <div>
            <label for="note-message" class="block text-xs text-[#a2b3a8] mb-1">Message</label>
            <textarea id="note-message" rows="3" required="" placeholder="How can we work together?" class="w-full rounded-lg border border-[#233c30] bg-[#0b1611] px-3 py-2 text-sm text-[#f2efe9] placeholder-[#5e7266] focus:border-[#cbb07a] focus:outline-none"></textarea>
          </div>
          <button type="submit" class="btn-primary w-full rounded-lg py-2 text-sm font-semibold">
            Send Message
          </button>
          <p id="form-feedback" class="hidden text-xs text-[#cbb07a]"></p>
        </form>
      </div>
    </section>

    <footer class="mt-16 border-t border-[#233c30] pt-6 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-[#7d8f83]">
      <p>© <span id="footer-year">2026</span> <span id="footer-name" class="text-[#f2efe9]">Bridget Houghton</span></p>
      <p>Hosted on GitHub Pages</p>
    </footer>
  </main>

  <!-- Project Detail Modal -->
  <div id="project-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/75 p-4 backdrop-blur-sm" role="dialog" aria-modal="true" aria-labelledby="modal-title">
    <div class="card w-full max-w-md rounded-xl p-6">
      <div class="flex items-start justify-between gap-4">
        <div>
          <span id="modal-category" class="text-xs font-medium uppercase tracking-wider text-[#cbb07a]"></span>
          <h3 id="modal-title" class="font-editorial mt-1 text-xl font-semibold text-[#f2efe9]"></h3>
        </div>
        <button id="close-modal-btn" type="button" class="rounded-lg p-1 text-[#a2b3a8] hover:bg-[#172b21] hover:text-[#f2efe9]" aria-label="Close modal">
          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="x" class="lucide lucide-x h-5 w-5"><path d="M18 6 6 18"></path><path d="m6 6 12 12"></path></svg>
        </button>
      </div>
      <p id="modal-desc" class="mt-3 text-sm leading-relaxed text-[#d2d9d4]"></p>
      <div class="mt-6 flex items-center justify-end gap-2.5">
        <button id="modal-close-secondary" type="button" class="btn-secondary rounded-lg px-3.5 py-2 text-xs font-medium">Close</button>
        <a id="modal-link" href="#projects" target="_blank" rel="noopener noreferrer" class="btn-primary inline-flex items-center gap-1.5 rounded-lg px-3.5 py-2 text-xs font-semibold">
          <span>View Project</span>
          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="arrow-up-right" class="lucide lucide-arrow-up-right h-3.5 w-3.5"><path d="M7 7h10v10"></path><path d="M7 17 17 7"></path></svg>
        </a>
      </div>
    </div>
  </div>

  <!-- Customize & Export Drawer -->
  <div id="editor-drawer" class="fixed inset-0 z-50 justify-end bg-black/65 backdrop-blur-sm flex hidden">
    <div class="flex h-full w-full max-w-md flex-col border-l border-[#233c30] bg-[#0b1611] shadow-2xl">
      <div class="flex items-center justify-between border-b border-[#233c30] px-5 py-4">
        <div>
          <h2 class="font-editorial text-lg font-semibold text-[#f2efe9]">Customize Site</h2>
          <p class="text-xs text-[#a2b3a8]">Edit your details and download <code class="text-[#cbb07a]">index.html</code>.</p>
        </div>
        <button id="close-editor-btn" type="button" class="rounded-lg p-1 text-[#a2b3a8] hover:bg-[#172b21] hover:text-[#f2efe9]" aria-label="Close customizer">
          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="x" class="lucide lucide-x h-5 w-5"><path d="M18 6 6 18"></path><path d="m6 6 12 12"></path></svg>
        </button>
      </div>

      <div class="flex-1 space-y-4 overflow-y-auto px-5 py-4 text-sm">
        <div>
          <label for="edit-name" class="block text-xs font-medium text-[#a2b3a8] mb-1">Display Name</label>
          <input id="edit-name" type="text" class="w-full rounded-lg border border-[#233c30] bg-[#112019] px-3 py-2 text-[#f2efe9] focus:border-[#cbb07a] focus:outline-none">
        </div>
        <div>
          <label for="edit-tagline" class="block text-xs font-medium text-[#a2b3a8] mb-1">Tagline / Intro</label>
          <input id="edit-tagline" type="text" class="w-full rounded-lg border border-[#233c30] bg-[#112019] px-3 py-2 text-[#f2efe9] focus:border-[#cbb07a] focus:outline-none">
        </div>
        <div>
          <label for="edit-bio" class="block text-xs font-medium text-[#a2b3a8] mb-1">About / Bio</label>
          <textarea id="edit-bio" rows="3" class="w-full rounded-lg border border-[#233c30] bg-[#112019] px-3 py-2 text-[#f2efe9] focus:border-[#cbb07a] focus:outline-none"></textarea>
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label for="edit-location" class="block text-xs font-medium text-[#a2b3a8] mb-1">Location</label>
            <input id="edit-location" type="text" class="w-full rounded-lg border border-[#233c30] bg-[#112019] px-3 py-2 text-[#f2efe9] focus:border-[#cbb07a] focus:outline-none">
          </div>
          <div>
            <label for="edit-reading" class="block text-xs font-medium text-[#a2b3a8] mb-1">Currently Reading</label>
            <input id="edit-reading" type="text" class="w-full rounded-lg border border-[#233c30] bg-[#112019] px-3 py-2 text-[#f2efe9] focus:border-[#cbb07a] focus:outline-none">
          </div>
        </div>
        <div>
          <label for="edit-email" class="block text-xs font-medium text-[#a2b3a8] mb-1">Email Address</label>
          <input id="edit-email" type="email" class="w-full rounded-lg border border-[#233c30] bg-[#112019] px-3 py-2 text-[#f2efe9] focus:border-[#cbb07a] focus:outline-none">
        </div>
        <div>
          <label for="edit-github" class="block text-xs font-medium text-[#a2b3a8] mb-1">GitHub URL</label>
          <input id="edit-github" type="url" class="w-full rounded-lg border border-[#233c30] bg-[#112019] px-3 py-2 text-[#f2efe9] focus:border-[#cbb07a] focus:outline-none">
        </div>
        <div>
          <label for="edit-linkedin" class="block text-xs font-medium text-[#a2b3a8] mb-1">LinkedIn URL</label>
          <input id="edit-linkedin" type="url" class="w-full rounded-lg border border-[#233c30] bg-[#112019] px-3 py-2 text-[#f2efe9] focus:border-[#cbb07a] focus:outline-none">
        </div>
      </div>

      <div class="flex flex-col gap-2 border-t border-[#233c30] p-5">
        <button id="download-html-btn" type="button" class="btn-primary flex w-full items-center justify-center gap-2 rounded-lg py-2.5 text-sm font-semibold">
          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="download" class="lucide lucide-download h-4 w-4"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path><polyline points="7 10 12 15 17 10"></polyline><line x1="12" x2="12" y1="15" y2="3"></line></svg>
          <span>Download index.html</span>
        </button>
        <button id="reset-defaults-btn" type="button" class="btn-secondary w-full rounded-lg py-2 text-xs font-medium text-[#a2b3a8]">
          Reset to Defaults
        </button>
      </div>
    </div>
  </div>

  <!-- Toast Notification -->
  <div id="toast" class="pointer-events-none fixed bottom-5 left-1/2 z-50 -translate-x-1/2 translate-y-4 rounded-lg border border-[#cbb07a]/50 bg-[#112019] px-4 py-2 text-xs font-medium text-[#f2efe9] opacity-0 shadow-xl transition-all duration-200"></div>

  <script>
    const DEFAULT_STATE = {"name":"Bridget Houghton","tagline":"Investment Data Analyst","bio":"Write a concise introduction about your background, what you focus on, and the kind of work you enjoy. Keep it clear and direct so visitors immediately understand what you do.","tags":["Investment Analytics","Financial Modeling","Data Pipelines","Python & SQL"],"reading":"The Overstory — R. Powers","location":"Your City, State","focus":"Investment data & portfolio analytics","email":"you@example.com","activeFilter":"All","socials":[{"id":"github","label":"GitHub","handle":"@yourhandle","url":"https://github.com","icon":"github"},{"id":"linkedin","label":"LinkedIn","handle":"in/yourname","url":"https://linkedin.com","icon":"linkedin"},{"id":"substack","label":"Writing","handle":"Essays & Notes","url":"https://substack.com","icon":"book-open"},{"id":"website","label":"Resume / CV","handle":"PDF or Link","url":"https://github.com","icon":"file-text"}],"projects":[{"id":"proj-1","title":"Project One","category":"Featured","summary":"A concise summary of a key project, its purpose, and the outcome.","details":"Replace this with the full context of your project—the problem you solved, the stack you used, and key results.","url":"https://github.com"},{"id":"proj-2","title":"Essays & Research","category":"Writing","summary":"Long-form notes on software craft, design systems, and reading.","details":"Link to your Substack, blog, or a Markdown essays folder inside your GitHub repository.","url":"https://substack.com"},{"id":"proj-3","title":"Open Source Utility","category":"Code","summary":"A lightweight developer tool or library maintained on GitHub.","details":"Highlight a repository, CLI utility, or template you share with the community.","url":"https://github.com"}]};

    const STORAGE_KEY = 'forest_pro_site_v1';

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          return { ...DEFAULT_STATE, ...JSON.parse(raw) };
        }
      } catch (e) {}
      return JSON.parse(JSON.stringify(DEFAULT_STATE));
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (e) {}
    }

    let state = loadState();
    let toastTimer = null;

    function showToast(msg) {
      const toast = document.getElementById('toast');
      toast.textContent = msg;
      toast.classList.remove('opacity-0', 'translate-y-4');
      toast.classList.add('opacity-100', 'translate-y-0');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.add('opacity-0', 'translate-y-4');
        toast.classList.remove('opacity-100', 'translate-y-0');
      }, 2500);
    }

    function getInitials(name) {
      const parts = (name || 'YN').trim().split(/\s+/);
      if (parts.length === 1) return parts[0].slice(0, 2).toUpperCase();
      return (parts[0][0] + parts[parts.length - 1][0]).toUpperCase();
    }

    function renderProfile() {
      document.getElementById('nav-monogram').textContent = getInitials(state.name);
      document.getElementById('nav-brand').textContent = state.name;
      document.getElementById('hero-name').textContent = state.name;
      document.getElementById('hero-tagline').textContent = state.tagline;
      document.getElementById('about-bio').textContent = state.bio;
      document.getElementById('desk-reading').textContent = state.reading;
      document.getElementById('desk-location').textContent = state.location;
      document.getElementById('desk-focus').textContent = state.focus;
      document.getElementById('contact-email-display').textContent = state.email;
      document.getElementById('footer-name').textContent = state.name;

      const tagsEl = document.getElementById('about-tags');
      tagsEl.innerHTML = '';
      state.tags.forEach(tag => {
        const span = document.createElement('span');
        span.className = 'rounded-md border border-[#233c30] bg-[#112019] px-2.5 py-1 text-xs text-[#a2b3a8]';
        span.textContent = tag;
        tagsEl.appendChild(span);
      });
    }

    function renderProjects() {
      const categories = ['All', ...new Set(state.projects.map(p => p.category))];
      const filtersEl = document.getElementById('project-filters');
      filtersEl.innerHTML = '';

      categories.forEach(cat => {
        const btn = document.createElement('button');
        btn.type = 'button';
        const isActive = state.activeFilter === cat;
        btn.className = isActive
          ? 'rounded-lg bg-[#cbb07a] px-3 py-1 text-xs font-semibold text-[#0b1611]'
          : 'rounded-lg border border-[#233c30] bg-[#112019] px-3 py-1 text-xs font-medium text-[#a2b3a8] hover:border-[#cbb07a]/50 hover:text-[#f2efe9]';
        btn.textContent = cat;
        btn.addEventListener('click', () => {
          state.activeFilter = cat;
          renderProjects();
        });
        filtersEl.appendChild(btn);
      });

      const grid = document.getElementById('projects-grid');
      grid.innerHTML = '';

      const visible = state.activeFilter === 'All'
        ? state.projects
        : state.projects.filter(p => p.category === state.activeFilter);

      visible.forEach(proj => {
        const card = document.createElement('article');
        card.className = 'card flex flex-col justify-between rounded-xl p-5';

        const top = document.createElement('div');
        const badge = document.createElement('span');
        badge.className = 'text-[11px] font-medium uppercase tracking-wider text-[#cbb07a]';
        badge.textContent = proj.category;

        const title = document.createElement('h3');
        title.className = 'font-editorial mt-1.5 text-lg font-semibold text-[#f2efe9]';
        title.textContent = proj.title;

        const summary = document.createElement('p');
        summary.className = 'mt-1.5 text-sm leading-relaxed text-[#a2b3a8]';
        summary.textContent = proj.summary;

        top.appendChild(badge);
        top.appendChild(title);
        top.appendChild(summary);

        const actions = document.createElement('div');
        actions.className = 'mt-5 flex items-center justify-between border-t border-[#233c30] pt-3';

        const detailBtn = document.createElement('button');
        detailBtn.type = 'button';
        detailBtn.className = 'text-xs font-medium text-[#cbb07a] hover:underline';
        detailBtn.textContent = 'Details';
        detailBtn.addEventListener('click', () => openProjectModal(proj));

        const extLink = document.createElement('a');
        extLink.href = proj.url;
        extLink.target = '_blank';
        extLink.rel = 'noopener noreferrer';
        extLink.className = 'inline-flex items-center gap-1 text-xs text-[#a2b3a8] hover:text-[#f2efe9]';
        extLink.innerHTML = '<span>Open</span><i data-lucide="arrow-up-right" class="h-3.5 w-3.5"></i>';

        actions.appendChild(detailBtn);
        actions.appendChild(extLink);

        card.appendChild(top);
        card.appendChild(actions);
        grid.appendChild(card);
      });

      if (window.lucide) window.lucide.createIcons();
    }

    function renderSocials() {
      const list = document.getElementById('social-links-list');
      list.innerHTML = '';

      state.socials.forEach(s => {
        const a = document.createElement('a');
        a.href = s.url;
        a.target = '_blank';
        a.rel = 'noopener noreferrer';
        a.className = 'card flex items-center justify-between rounded-xl px-3.5 py-3 hover:bg-[#172b21]';
        a.innerHTML = `
          <div class="flex items-center gap-3 min-w-0">
            <i data-lucide="${s.icon}" class="h-4 w-4 shrink-0 text-[#cbb07a]"></i>
            <div class="min-w-0">
              <p class="text-sm font-medium text-[#f2efe9]">${s.label}</p>
              <p class="truncate text-xs text-[#a2b3a8]">${s.handle}</p>
            </div>
          </div>
          <i data-lucide="arrow-up-right" class="h-3.5 w-3.5 shrink-0 text-[#a2b3a8]"></i>
        `;
        list.appendChild(a);
      });

      if (window.lucide) window.lucide.createIcons();
    }

    function openProjectModal(proj) {
      document.getElementById('modal-category').textContent = proj.category;
      document.getElementById('modal-title').textContent = proj.title;
      document.getElementById('modal-desc').textContent = proj.details;
      document.getElementById('modal-link').href = proj.url;
      const modal = document.getElementById('project-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeProjectModal() {
      const modal = document.getElementById('project-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function syncEditorInputs() {
      document.getElementById('edit-name').value = state.name;
      document.getElementById('edit-tagline').value = state.tagline;
      document.getElementById('edit-bio').value = state.bio;
      document.getElementById('edit-reading').value = state.reading;
      document.getElementById('edit-location').value = state.location;
      document.getElementById('edit-email').value = state.email;
      const gh = state.socials.find(s => s.id === 'github');
      const li = state.socials.find(s => s.id === 'linkedin');
      document.getElementById('edit-github').value = gh ? gh.url : '';
      document.getElementById('edit-linkedin').value = li ? li.url : '';
    }

    function openEditor() {
      syncEditorInputs();
      const drawer = document.getElementById('editor-drawer');
      drawer.classList.remove('hidden');
      drawer.classList.add('flex');
    }

    function closeEditor() {
      const drawer = document.getElementById('editor-drawer');
      drawer.classList.add('hidden');
      drawer.classList.remove('flex');
    }

    function copyText(text) {
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(text).then(() => {
          showToast('Email copied to clipboard');
        }).catch(() => fallbackCopy(text));
      } else {
        fallbackCopy(text);
      }
    }

    function fallbackCopy(text) {
      const ta = document.createElement('textarea');
      ta.value = text;
      ta.style.position = 'fixed';
      ta.style.opacity = '0';
      document.body.appendChild(ta);
      ta.select();
      try {
        document.execCommand('copy');
        showToast('Email copied to clipboard');
      } catch (e) {
        showToast('Copy failed—select email manually');
      }
      document.body.removeChild(ta);
    }

    function downloadCustomizedHtml() {
      const docClone = document.documentElement.cloneNode(true);
      const drawer = docClone.querySelector('#editor-drawer');
      if (drawer) drawer.classList.add('hidden');
      const modal = docClone.querySelector('#project-modal');
      if (modal) modal.classList.add('hidden');

      const serialized = JSON.stringify(state).replace(/<\//g, '<\\/');
      const scripts = docClone.querySelectorAll('script');
      scripts.forEach(sc => {
        if (sc.textContent.includes('const DEFAULT_STATE =')) {
          sc.textContent = sc.textContent.replace(
            /const DEFAULT_STATE = [\s\S]*?const STORAGE_KEY/,
            `const DEFAULT_STATE = ${serialized};\n\n    const STORAGE_KEY`
          );
        }
      });

      const blob = new Blob(['<!DOCTYPE html>\n' + docClone.outerHTML], { type: 'text/html' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'index.html';
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      showToast('Downloaded index.html');
    }

    function bindEvents() {
      document.getElementById('open-editor-btn').addEventListener('click', openEditor);
      document.getElementById('close-editor-btn').addEventListener('click', closeEditor);
      document.getElementById('close-modal-btn').addEventListener('click', closeProjectModal);
      document.getElementById('modal-close-secondary').addEventListener('click', closeProjectModal);

      document.getElementById('project-modal').addEventListener('click', (e) => {
        if (e.target.id === 'project-modal') closeProjectModal();
      });
      document.getElementById('editor-drawer').addEventListener('click', (e) => {
        if (e.target.id === 'editor-drawer') closeEditor();
      });

      document.getElementById('copy-email-btn').addEventListener('click', () => {
        copyText(state.email);
      });

      document.getElementById('contact-form').addEventListener('submit', (e) => {
        e.preventDefault();
        const name = document.getElementById('note-name').value.trim();
        const email = document.getElementById('note-email').value.trim();
        const msg = document.getElementById('note-message').value.trim();
        const feedback = document.getElementById('form-feedback');

        if (!name || !email || !msg) {
          feedback.textContent = 'Please fill in your name, email, and message.';
          feedback.classList.remove('hidden');
          return;
        }
        feedback.textContent = `Thanks, ${name}! (Preview mode: connect Formspree or your email for live submissions.)`;
        feedback.classList.remove('hidden');
        e.target.reset();
        showToast('Message previewed');
      });

      const bindField = (id, key) => {
        document.getElementById(id).addEventListener('input', (e) => {
          state[key] = e.target.value;
          saveState();
          renderProfile();
        });
      };

      bindField('edit-name', 'name');
      bindField('edit-tagline', 'tagline');
      bindField('edit-bio', 'bio');
      bindField('edit-reading', 'reading');
      bindField('edit-location', 'location');
      bindField('edit-email', 'email');

      document.getElementById('edit-github').addEventListener('input', (e) => {
        const gh = state.socials.find(s => s.id === 'github');
        if (gh) gh.url = e.target.value || 'https://github.com';
        saveState();
        renderSocials();
      });

      document.getElementById('edit-linkedin').addEventListener('input', (e) => {
        const li = state.socials.find(s => s.id === 'linkedin');
        if (li) li.url = e.target.value || 'https://linkedin.com';
        saveState();
        renderSocials();
      });

      document.getElementById('download-html-btn').addEventListener('click', downloadCustomizedHtml);

      document.getElementById('reset-defaults-btn').addEventListener('click', () => {
        state = JSON.parse(JSON.stringify(DEFAULT_STATE));
        saveState();
        syncEditorInputs();
        renderProfile();
        renderProjects();
        renderSocials();
        showToast('Reset to defaults');
      });
    }

    function init() {
      renderProfile();
      renderProjects();
      renderSocials();
      bindEvents();
      if (window.lucide) window.lucide.createIcons();
    }

    init();
  </script>

</body></html>
