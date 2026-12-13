import pypandoc

readme = """# My Car Showroom

A responsive luxury car showroom website built with HTML, Tailwind CSS, and JavaScript. The page presents a curated vehicle collection with a dark charcoal and gold visual theme.

## Features

- Responsive navigation bar with a mobile menu.
- Hero section with links to the inventory and booking form.
- Vehicle inventory cards for:
  - 2025 Ferrari 12Cilindri
  - 2025 Aston Martin Vantage
  - 2025 Rolls-Royce Spectre
- Inventory filters for All, V12, Twin-Turbo V8, and Electric vehicles.
- Vehicle category section: Sports Cars, Luxury Cars, SUVs, Sedans, and Electric Cars.
- About section describing the showroom.
- Services section covering buying and selling, financing, maintenance, and test-drive booking.
- Inquiry form with name, email, phone, vehicle selection, and message fields.
- Contact information and footer navigation.

## Technologies Used

- **HTML5** — page structure and content.
- **Tailwind CSS** — styling, loaded from the Tailwind CDN.
- **JavaScript** — mobile menu, inventory filtering, and inquiry-form feedback.
- **Google Fonts** — Bodoni Moda and DM Sans.
- **Material Symbols** — interface icons.

## Project Files

```text
my-car-showroom/
└── index.html
```

Save the supplied webpage as `index.html` inside your project folder. Add this `README.md` file beside it.

## How to Run

1. Download or copy the project files to your computer.
2. Make sure the main HTML file is named `index.html`.
3. Open the project folder in Visual Studio Code.
4. Open `index.html` in a browser, or use the VS Code Live Server extension.
5. Keep an internet connection available because Tailwind CSS, Google Fonts, Material Symbols, and the displayed images are loaded from online services.

No build step or package installation is required for this current CDN-based version.

## Important Notes

- This is a **front-end demonstration**. The HTML file does not include a server, database, or admin dashboard.
- The inquiry form currently displays a thank-you message and resets the form. It does **not** send or store customer information.
- Vehicle names, specifications, prices, showroom address, phone number, and email are sample content in the page. Update them with verified business information before publishing.
- External image and font resources may require an internet connection and may change or become unavailable.
- The footer's Privacy Policy link currently points to the home section; replace it with a real privacy-policy page before using the site publicly.

## Customization

- **Vehicle details:** Edit the vehicle cards in the `Our Curated Vehicles` section of `index.html`.
- **Categories and services:** Update the corresponding sections in the HTML.
- **Contact details:** Change the address, phone number, and email in the Contact Us section.
- **Colors and typography:** Adjust the Tailwind configuration and CSS in the `<head>` section.
- **Images:** Replace the image URLs in the `<img>` elements with your own licensed image URLs or local image paths.

## Future Improvements

- Connect the inquiry form to a backend or email service.
- Add a database to manage vehicle inventory and inquiries.
- Add individual vehicle detail pages.
- Add search and sorting options for vehicles.
- Create a real privacy-policy page and update social-media links.

## License

No license information is included in the supplied HTML file. Add a license section if you plan to distribute or publish this project.
"""

output_path = "/mnt/data/README.md"
pypandoc.convert_text(readme, "md", format="md", outputfile=output_path, extra_args=["--standalone"])
print(output_path)
