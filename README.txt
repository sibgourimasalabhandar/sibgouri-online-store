SIBGOURI MASALA BHANDAR — updated catalogue website

Included categories:
- Everyday spices: chilli, turmeric, coriander, cumin, garam masala
- Special spices: meat masala, fish masala, chicken masala, biryani masala
- Tea masala
- Grocery: dal, oil, atta, maida, besan, suji

Each product card includes Bengali and English names, a short description, package-size selector and WhatsApp order button. No product prices are displayed.

Before publishing:
1. Product entries, photos, package sizes and stock are starter/sample entries. Check them against your actual products.
2. WhatsApp number is intentionally blank. In index.html find const WHATSAPP_NUMBER=""; and later enter the country code + phone number using digits only.
3. Until a number is added, the WhatsApp button shows a message that ordering will start soon.
4. No online payment is enabled.
5. Keep a backup of the current live website before replacing files.
6. This ZIP can be edited without Netlify AI Agent credits. A production deploy to Netlify is still needed to make the new version live.


MULTI-PRODUCT CART:
- Customers choose package size and tap "কার্টে যোগ করুন" for each product.
- They can add multiple different products and sizes, adjust quantities (+ / -), or remove items.
- One checkout button composes the full order list into a single WhatsApp message.
- No product prices or totals are displayed.
- WhatsApp number remains blank. Set const WHATSAPP_NUMBER="" in index.html later to your WhatsApp number in international digits format (country code + number, no + sign, spaces or dashes).
- With a blank number, the checkout button displays a notice; it does not send the order.


SUPABASE CONNECTION (added):
- index.html now reads active products from the Supabase table named `products`.
- Run `supabase-setup.sql` in Supabase Dashboard > SQL Editor > New query.
- Add product rows in Table Editor > products. Use category values: daily, special, tea, dal, oil, flour, grocery.
- `sizes` must be a JSON array, for example: ["৫০ গ্রাম","১০০ গ্রাম"].
- `image_id` is an optional Unsplash photo ID (the part beginning with photo-), not a full URL.
- The website uses the public Publishable Key in browser code. Never put a Secret/service_role key in website code.
- If the products table is empty or unreachable, the website temporarily shows its built-in sample catalogue.
- The WhatsApp number is still blank; set WHATSAPP_NUMBER in index.html before accepting orders.


DATABASE COMPATIBILITY NOTE (IMPORTANT):
This ZIP has been matched to the existing Supabase products table shown in the user's dashboard. It reads products where active=true, uses sizes as text[], and maps Bengali category names to the website's category filters. Do NOT run the included older supabase-setup.sql against the existing project; it describes a different schema. Keep the existing tables and product rows.
