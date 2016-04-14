# Fix Banner / Popup
* ad space size is fixed across different platforms

# Smart Banner / Popup
* Resize ad space width and height by the aspect ratio of each pixel changes.
  * Eg: 320x50 > 360x56
* Support Image-only & HTML creative.
* HTML creative also need to handle this aspect ratio change
* Mostly the ratio changed by parent container

# Responsive Banner / Popup
* Resize by specific size, such as 320x50 > 468x60 > 768 x 90.
* Require creative have at least 3 version on different size 
  * mobile > tablet > desktop. 
* Require to split into 3 ad codes
* Affiliate should be handle.
