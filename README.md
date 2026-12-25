# Project 05 — Cartly Mini E-Commerce App

A responsive mini online store built with HTML, CSS and vanilla JavaScript for the InternCircle Full Stack Web Development Project 05.

## Project choice
I chose the **Mini E-Commerce App / Shopping Cart** option.

## Features
- Eight sample products stored in a JavaScript array of objects (ID, name, numeric price, category, emoji/image text and description)
- Product cards dynamically rendered from the array
- Category filters and product search
- Add-to-cart functionality using product IDs
- Increase/decrease item quantities and remove products
- Cart item count, line totals, subtotal, delivery fee and grand total
- ₹40 delivery fee for subtotals below ₹500; free delivery at ₹500 and above
- Currency formatted using `toLocaleString('en-IN', { style: 'currency', currency: 'INR' })`
- Cart saved in localStorage and restored after refresh
- Modal checkout preview using the HTML `dialog` element
- Checkout is a demonstration only: no payment details are requested and no payment is taken
- Responsive desktop and mobile layout

## Run locally
1. Download and extract this project folder.
2. Open `index.html` in a browser, or open the folder in VS Code and use Live Server.
3. Add products, change quantities, remove products and refresh the page to test saved cart state.
4. Select **Review order** to open the demo checkout preview.

## Cart total calculation
- Subtotal = sum of each product's numeric price multiplied by its quantity.
- Delivery = ₹40 when subtotal is greater than ₹0 and less than ₹500.
- Delivery = free when subtotal is ₹500 or more.
- Grand total = subtotal + delivery.

The subtotal uses JavaScript `reduce()`, and products are looked up by their stable product ID using `find()`.

## Publish with GitHub Pages
1. Create a **public** repository named `ritesh-mini-ecommerce`.
2. Upload `index.html`, `style.css`, `app.js` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under Build and deployment, select **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then click Save.
6. After deployment, the live app URL will look like:
   `https://YOUR-GITHUB-USERNAME.github.io/ritesh-mini-ecommerce/`

The code repository URL will look like:
`https://github.com/YOUR-GITHUB-USERNAME/ritesh-mini-ecommerce`

## Testing checklist
- [ ] All eight products appear from the JavaScript data array.
- [ ] Add the same product more than once.
- [ ] Increase and decrease quantity.
- [ ] Remove a product and remove the final product.
- [ ] Confirm empty-cart message appears.
- [ ] Confirm ₹40 delivery below ₹500 and free delivery at/above ₹500.
- [ ] Refresh the page and confirm cart is restored.
- [ ] Open and close the checkout preview.
- [ ] Confirm checkout clearly says no payment is taken.
- [ ] Test the layout on a mobile screen.
