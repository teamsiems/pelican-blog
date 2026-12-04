pelican-import --wpfile -o content -m markdown teamsiems-wp-posts.xml

12:12 PM 4/18/2026
pelican-import --wpfile -o content -m markdown teamsiems.WordPress.2026-04-18.xml
pelican content
pelican --listen

3:38 PM 5/28/2026
Files with images without title or alt text:
[x] content\215.md (1 image(s))
[x] content\218.md (1 image(s))
content\black-mask-black-flag.md (1 image(s))
content\breaking-records-in-heat-and-inflation.md (1 image(s))
content\expect-polar-coaster-this-winter.md (1 image(s))
content\five-presidents-visit-aggieland.md (1 image(s))
content\former-president-trump-shot.md (1 image(s))
content\hurricane-harvey.md (1 image(s))
content\hurricane-jose.md (1 image(s))
content\hurricane-maria.md (1 image(s))
content\hurricanes-irma-jose-katia.md (1 image(s))
content\president-tests-positive-for-covid-19.md (1 image(s))
content\qr-code.md (1 image(s))
content\rubix-cube-solution.md (1 image(s))
content\the-2018-hurricane-season.md (2 image(s))
content\the-2019-hurricane-season.md (1 image(s))
content\the-2020-hurricane-season.md (3 image(s))
content\the-2022-hurricane-season.md (1 image(s))
content\the-2024-hurricane-season.md (1 image(s))
content\the-2025-hurricane-season.md (1 image(s))
content\these-ununitedstates.md (1 image(s))
content\tropical-storm-to-hurricane-nate.md (1 image(s))
content\u-s-capitol-mobbed.md (1 image(s))

3:39 PM 5/28/2026
Files that need (a slug) to be renamed:
[x] 215.md -> web-usability-training-10-30-2008.md
[x] 217.md -> web-usability-training-10-31-2008.md
[x] 218.md -> web-site-navigation-schema-proof.md
[x] 248.md -> xslt-and-org-apache-xalan-xslt-process.md

Try exporting them after changing them in WordPress.

11:25 AM 11/19/2026
pelican-import --wpfile -o content -m markdown teamsiems.WordPress.2026-11-19.xml
pelican content
pelican --listen

11:52 AM 11/19/2026
[11:50:57] WARNING  Empty alt attribute for image farmers-almanac-map-2019.jpg?_i=AA in C:\xampp\htdocs\pelican-blog\content\expect-polar-coaster-this-winter.md         readers.py:734
           WARNING  Empty alt attribute for image QR-Code.jpg?_i=AA in C:\xampp\htdocs\pelican-blog\content\qr-code.md                                                   readers.py:734
[11:50:58] WARNING  Empty alt attribute for image Hurricane-Fiona-20220919.png?_i=AA in C:\xampp\htdocs\pelican-blog\content\the-2022-hurricane-season.md                readers.py:734
           WARNING  Empty alt attribute for image Tropical-Storm-Ian-20220924.png?_i=AA in C:\xampp\htdocs\pelican-blog\content\the-2022-hurricane-season.md             readers.py:734
           WARNING  Other images have empty alt attributes                                                                                                               readers.py:734
Done: Processed 591 articles, 0 drafts, 0 hidden articles, 0 pages, 0 hidden pages and 0 draft pages in 4.70 seconds.


5:35 PM 11/21/2026
pelican-import --wpfile -o content -m markdown --dir-page teamsiems.WordPress.2026-11-21.xml
pelican content
pelican --listen

3:14 PM 11/23/2026
pelican-import --wpfile -o content -m markdown --dir-page teamsiems.WordPress.2026-11-23.xml
pelican content
pelican --listen

3:40 PM 11/24/2026
pelican-import --wpfile -o content -m markdown --dir-page teamsiems.WordPress.2026-11-24.xml
pelican content
pelican --listen

10:03 AM 12/1/2026
pelican-import --wpfile -o content -m markdown --dir-page teamsiems.WordPress.2026-12-01.xml
pelican content
pelican -l -r

5:10 PM 12/2/2026
----------
How to set it up on your other computer

1. Make sure your fork is on GitHub
On your current computer, open PowerShell:
cd C:\xampp\htdocs\pelican
git push origin wordpress-importer

This uploads your committed changes to your GitHub fork:

github.com/teamsiems/pelican

If it says Everything up-to-date, you're good.

2. Clone your Pelican fork on the other computer
On the other computer, open PowerShell:
cd C:\xampp\htdocs
git clone -b wordpress-importer https://github.com/teamsiems/pelican.git pelican

This creates:
C:\xampp\htdocs\pelican

with your customized importer.

3. Set up the blog project
You'll also need your pelican-blog project on the other computer. If it's hosted on GitHub, clone it. Otherwise, copy the project files over.

Then create a new virtual environment:
cd C:\xampp\htdocs\pelican-blog
py -m venv .venv
.\.venv\Scripts\Activate.ps1

Install your customized Pelican fork:
python -m pip install -e C:\xampp\htdocs\pelican

This recreates the editable connection between the two directories.

4. Verify the connection
Run:
python -c "import pelican; print(pelican.__file__)"

You should see:
C:\xampp\htdocs\pelican\pelican\__init__.py

That's confirmation that the blog is using your customized Pelican source.
Keeping both computers synchronized
Whenever you change the Pelican importer on either computer:
- Commit and push the changes to GitHub.
- On the other computer, run git pull origin wordpress-importer from the Pelican directory.
You don't need to reinstall Pelican after ordinary source-code changes because the installation is editable.

One important distinction: Your virtual environment is not shared between computers. Each computer gets its own .venv, but both can use the same GitHub-hosted Pelican fork.
------------

11:25 AM 12/4/2026
pelican-import --wpfile -o content -m markdown --dir-page teamsiems.WordPress.2026-12-04.xml
pelican content
pelican -l -r
