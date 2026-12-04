MDM MODE 3 — EASY-TO-EDIT WEBSITE CODES (10 WEBSITES)

WHAT IS IMPROVED
- HTML is spaced and indented instead of being crowded together.
- CSS has one property per line, so each design setting is easy to find.
- Sections have clear labels: HEADER / NAVBAR, HERO, ITEMS / CARDS, ABOUT / FEATURES, ENQUIRY FORM, FOOTER, JAVASCRIPT.
- Existing text, images, links, responsive layout and JavaScript behavior are preserved.

HOW TO FIND A PART OF THE WEBSITE
1. Open the HTML file in VS Code or Notepad++.
2. Press Ctrl + F and search for the section ID or class below.
3. Edit only that section's HTML or the matching CSS rule.

SECTION MAP (same structure in all 10 files)
- HEADER / NAVBAR: search for <header> or .nav / .logo / nav
- TOP BANNER: search for id="home" or .hero
- MAIN CARDS / LIST: search for id="items" or .item-card / .cards
- ABOUT / FEATURES: search for id="about" or .extras / .extra-card
- ENQUIRY FORM: search for id="enquiry" or .form-box / .form-grid
- FOOTER: search for <footer>
- SEARCH + FORM ACTIONS: search for JAVASCRIPT or "Search:"

EASY CHANGES
- Change website name: edit the text inside <div class="logo">.
- Change top heading: edit the text inside <h1> in the HERO section.
- Change navigation names/links: edit the <nav> links in HEADER.
- Change a card: find <article class="card item-card"> and edit its heading, paragraph, price/date/details or image.
- Add a card: copy one complete <article class="card item-card"> ... </article> block and edit its content.
- Change an image: edit the image src, for example src="images/burger.jpg". Keep your image inside an images folder beside the HTML file.
- Change colors/sizes: find the CSS selector named in the section map (example: .hero, .card, footer) and edit its properties.
- Change form fields: edit the labels and input/select/textarea elements inside ENQUIRY FORM.
- Change footer text: edit text inside <footer>.

CSS QUICK GUIDE
- background / background-color = background color
- color = text color
- font-size = text size
- padding = inside spacing
- margin = outside spacing
- gap = space between flex/grid items
- width / max-width = element width
- border-radius = corner roundness
- grid-template-columns = number/width of card columns
- @media(max-width:700px) = mobile screen layout

IMPORTANT
- Keep the college-provided tailwind.css file in the same folder as these HTML files.
- Do not edit the college CSS file. These files only link to it.
- If your college file is named tailwind.min.css, update the link in each HTML file.
- Put your own photos in an images folder and update the src filenames.
- Forms are front-end demonstrations: they show a success message but do not send data to a server.
