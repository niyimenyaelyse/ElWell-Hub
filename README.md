# ElWell-Hub
health

## Publishing certificates

The Achievements section is part of the home page (`index.html`), and the eleven unique certificates currently in the `certificates` folder are listed there. A duplicate Kidney Supportive Care PDF is kept in the folder but is not listed twice. To add another certificate:

1. Copy the certificate PDF and a JPG image preview of its first page into the `certificates` folder. Use short filenames with no spaces, such as `nutrition-diploma-2024.pdf` and `nutrition-diploma-2024-preview.jpg`.
2. Add an entry to the `certificates` array near the end of `index.html`, with the certificate's title, issuing institution, date, description, preview image, and PDF filename. For example:

   ```js
   {
     title: 'Certificate in Nutrition',
     college: 'Example College',
     year: '2024',
     description: 'Completed coursework in nutrition and dietetics.',
     preview: 'certificates/nutrition-diploma-2024-preview.jpg',
     file: 'certificates/nutrition-certificate-2024.pdf'
   },
   {
     title: 'Certificate in Public Health',
     college: 'Another College',
     year: '2025',
     description: 'Completed public health studies.',
     preview: 'certificates/public-health-certificate-2025-preview.jpg',
     file: 'certificates/public-health-certificate-2025.jpg'
   }
   ```

   Separate multiple entries with commas, but do not leave a comma after the final entry. Supported preview formats are JPG, PNG, WEBP, and GIF.
3. Deploy the site. The certificate will be publicly visible to all visitors.

This static site does not accept uploads directly from visitors or save files to the website. Adding a certificate requires updating the project files and deploying the changes.
