# O.-html
Web Platform with Vercel Speed Insights

## Overview
This is an HTML-based OM Platform with integrated Vercel Speed Insights for performance monitoring.

## Features
- 🧠 AI Assistant for trading and scholarship analysis
- 💎 Invite code generation and sharing
- 👤 Demo login functionality
- 🌐 Google Translate integration
- 📊 Vercel Speed Insights for performance tracking

## Vercel Speed Insights Integration

This project includes Vercel Speed Insights to track real-time performance metrics. The integration follows the HTML implementation pattern as specified in the [Vercel Speed Insights documentation](https://vercel.com/docs/speed-insights).

### Implementation Details

The Speed Insights scripts are added before the closing `</body>` tag in `index.html`:

```html
<!-- Vercel Speed Insights -->
<script>
  window.si = window.si || function () { (window.siq = window.siq || []).push(arguments); };
</script>
<script defer src="/_vercel/speed-insights/script.js"></script>
```

### Setup Instructions

1. **Enable Speed Insights in Vercel Dashboard**
   - Go to your project in the Vercel dashboard
   - Navigate to the **Speed Insights** tab
   - Click **Enable** to activate the feature
   - Note: This will add routes at `/_vercel/speed-insights/*` after your next deployment

2. **Deploy to Vercel**
   ```bash
   vercel deploy
   ```

3. **Verify Installation**
   - After deployment, check your page source
   - Look for `/_vercel/speed-insights/script.js` in the body tag
   - Visit your dashboard to view performance metrics

### No Package Installation Required

Unlike framework-based implementations (React, Next.js, Vue, etc.), the HTML implementation doesn't require installing the `@vercel/speed-insights` package. The script is loaded directly from Vercel's CDN.

## Deployment

Deploy to Vercel:
```bash
vercel deploy
```

Or connect your Git repository to Vercel for automatic deployments on push/merge.

## File Structure

```
.
├── index.html          # Main HTML file with Speed Insights integration
└── README.md          # This file
```

## Speed Insights Benefits

- Track Core Web Vitals (LCP, FID, CLS)
- Monitor real user performance data
- Identify performance bottlenecks
- Privacy-compliant analytics

## Learn More

- [Vercel Speed Insights Documentation](https://vercel.com/docs/speed-insights)
- [Using Speed Insights](https://vercel.com/docs/speed-insights/using-speed-insights)
- [Speed Insights Metrics](https://vercel.com/docs/speed-insights/metrics)
- [Privacy Policy](https://vercel.com/docs/speed-insights/privacy-policy)
