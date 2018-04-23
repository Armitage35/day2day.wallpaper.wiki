# Unsplash API notes
## Purpose and intent
This piece of documentation aims at helping devs to find quick answers to questions about Unsplash API.

## Collection endpoint
Q. How many collections does the `collections/featured` endpoint returns?
A. It returns 10 collections by default but by using `page` or `per_page` in your parameters you can increase or decrease this number.

Q. How many pictures are returned as collection preview pictures?
A. It will return one cover picture in `cover_photo` but then 3 more are provided in `preview_photo` plus the cover picture (again)

Q. What is the difference between curated and featured?
A. Curated is by other users where featured means featured by Unsplash