# Mortgage Payment Calculator

A simple, interactive web-based calculator to help estimate monthly mortgage payments based on property price and various loan parameters.

## Features

- **Real-time calculations** - Results update instantly as you adjust parameters
- **Comprehensive breakdown** - See exactly what you're paying for:
  - Principal & interest (mortgage payment)
  - Hazard insurance
  - Mortgage insurance (PMI)
  - Property taxes
- **Multiple properties** - Compare monthly payments across different house prices
- **Responsive design** - Works on desktop, tablet, and mobile devices
- **No dependencies** - Pure HTML/CSS/JavaScript, runs entirely in the browser
- **Easy to customize** - Update default values in the form

## Quick Start

1. Open `index.html` in your web browser
2. Adjust the loan parameters (down payment, interest rate, etc.)
3. Enter comma-separated house prices you want to compare
4. Click "Calculate" to see the results

## How to Deploy

### GitHub Pages (Free)

1. Create a new GitHub repository named `mortgage-calculator`
2. Upload `index.html` and `README.md` to the repository
3. Go to Settings → Pages
4. Set Source to "Deploy from a branch" and select `main` branch
5. Your calculator will be live at `https://yourusername.github.io/mortgage-calculator`

### Other Hosting

You can deploy this anywhere that serves static files:
- Netlify (drag and drop upload)
- Vercel
- Firebase Hosting
- Any web server

## Parameters Explained

- **Down Payment (%)** - Percentage of the home price paid upfront (e.g., 20% is typical)
- **Loan Rate (% annual)** - Annual interest rate for the mortgage
- **Loan Term (years)** - Number of years to pay back the loan (30 years is most common)
- **Hazard Insurance ($ annual)** - Annual cost of homeowners insurance
- **Mortgage Insurance (% of loan)** - PMI percentage (only needed if down payment < 20%)
- **Property Tax (% of price annually)** - Annual property tax rate in your area

## Customization

Edit the default values in `index.html`:

```html
<input type="number" id="downPaymentPct" value="20" min="0" max="100" step="1">
```

Change the `value` attribute to set new defaults.

## Browser Support

Works on all modern browsers:
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers

## License

Free to use and modify for personal or commercial use.

## Support

For issues or feature requests, feel free to open a GitHub issue.
