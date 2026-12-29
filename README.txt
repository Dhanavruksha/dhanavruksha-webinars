DHANAVRUKSHA WEBINAR PAGE

HOW TO PUT IT ONLINE (existing Dhanavruksha repository)
1. Unzip the file. You get one folder called "webinars".
2. Open the GitHub repository, choose Add file > Upload files.
3. Drag in the whole "webinars" folder and commit.
4. The page can take up to 10 minutes to appear. It opens at:
   https://dhanavruksha.github.io/Dhanavruksha/webinars/

Upload the folder itself, not the files inside it. The repository already
has an index.html, and uploading this one next to it would replace the
current Dhanavruksha page.

IN A NEW REPOSITORY
Upload the files from inside the "webinars" folder, then go to
Settings > Pages, choose "Deploy from a branch", pick "main" and "/ (root)",
and save.

LATER CHANGES
All text and links are in index.html. Posters are in the images folder.
Each webinar's Register button changes to "This webinar has ended" when the
session finishes. The end time is the "data-ends" value on each webinar.
Remove data-ends to keep the button on.
