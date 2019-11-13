Each iteration is a complete and working application. Each iteration adds a small feature set that can be delivered in a relatively short period of time. The features are derived from the [Requirements](Requirements).

# ~~Iteration 1~~ (complete)

* Display a single photo with EXIF info.

# ~~Iteration 2~~ (complete)

* Import by polling a local directory for new image files.
* Display a gallery of photos, each thumbnail linking to the individual photo with EXIF info.

# ~~Iteration 3~~ (complete)

* Display a list of expeditions (ie, galleries), using a subset of thumbnails with highest rating

# ~~Iteration 4~~ (complete)

* Define the "best of" gallery based on EXIF rating.
* Structure app with "best of" on the front page
* Nav header links to home and to list of all Expeditions page

# ~~Iteration 5~~ (complete)

* Obfuscate filenames on import
* Lightbox/zoom on photo details page, navigation from photo details back to gallery (whatever gallery).
* Next/Previous buttons on photo details page to navigate through photos in collection (whatever collection)
* Try details as a popup on gallery, with zoom as a popup on details. Decide whether details is modal or a separate page.

# ~~Iteration 6~~ (complete)

* Photo storage optionally via S3
* EC2 instance with Jenkins and Wildfly. Jenkins auto-deploys from master. Verify configuration, documentation.
* Database in Aurora, verify configuration and commit.
* Any kind of automated testing at all.
* Deal with "retina" issues for photos and icons, pack icons into a single image, pre-load icons.

# ~~Launch nateroe.com~~ (complete)

* Launch this webapp on my domain using AWS EC2 and S3.

# Iteration 7

* Visitors can favorite photos.
* Add visitor favorites collection.

# Iteration 8

* User login with favorites roll-over

# Iteration 9

* User roles, admin role

# ...

# Iteration ???

* Third-party Auth (Google, Facebook, etc)
* Taxonomy
* Maps
* Animated Transitions


