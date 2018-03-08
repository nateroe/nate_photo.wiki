# Overview
The goal is to create a photography website to showcase a single photographer's work.

## Goals
* Display individual photos, with a pre-defined selection of EXIF-extracted data.
* Using a photo's location information, link to or embed Google Maps to show the location.
* Display a single photo full-screen without decoration.
* The front page displays a collection the photographer's most recent favorite photos (by EXIF rating).
* Display collections of photos, essentially the results of a search. "Photographer's most recent favorites" is a collection. Other top-level collections are: expeditions, taxonomy, location, and tags.
* A collection scrolls endlessly and only loads a few images at a time.
* A collection may or may not display the photos' descriptions as captions (expeditions would use this).
* Display a collection of photos full-screen without decoration as a slideshow.
* Display a list of expeditions ordered by date or by location. Each expedition automatically highlights its highest-rated photos, but the photographer may freely choose which photos to highlight.
* A photo may depict zero, one, or more species (taxonomy data).
* Display a tree of life. Every taxon of any rank links to a collection of photos based on the taxonomy data.
* On the server, many sizes of each image are stored so that the client can request the size closest-to-appropriate for on-screen display.
* Visitors can favorite photos, anonymously without an account. Use a long-lasting cookie or otherwise make an simple attempt to prevent anonymous double-favorites. 
* The same cookie is used to count "unique" visits.
* Visitors cannot comment. There is no comment system.
* Visitors may optionally create an account, in which case any previous anonymous favorites are rolled into the account.
* Account creation requires email verification. Handle "this is not my email address" use case, no login without verification. Email use statement is photographer-configurable (is it only used for password recovery or is it also used for announcements.)
* Visitor accounts can be flagged "friends and family" by the photographer.
* Individual photos and entire expeditions may be flagged "friends and family" which restricts visibility to logged-in visitors so flagged.
* Display a download link with each photo, exposing different resolution to regular visitors than to those flagged "friends and family"
* When viewing individual photos, "friends and family" get higher-res views and zoom feature in the full-screen view to show 1:1 high res.
* The photographer can send announcements to all registered, opt-in users, optionally restricted to those flagged "friends and family".
* The photographer can easily upload photos in bulk.
* As much as possible, try to derive all admin info from the EXIF so that the photos themselves are the source of the site's structure. Ideally there is nothing for the photographer to edit -- instead, edit in Lightroom and re-upload.
* The photographer can easily replace photos by re-uploading. Many photos may be replaced at once. Replacing a photo replaces the image resources at all sizes and also updates all EXIF info. (For purpose of replacement, a photo is the same as an existing photo if it has the same original filename and the date/time taken is the same. 

## Iteration Planning

# ~~Iteration 1~~

* Display a single photo with EXIF info.

# ~~Iteration 2~~

* Import by polling a local directory for new image files.
* Display a collection of photos, each thumbnail linking to the individual photo with EXIF info.

# Iteration 3

* Display a list of expeditions (ie, collections), using a subset of thumbnails with highest rating

# Iteration 4

* Define the "photographer's favorites" collection based on EXIF rating.
* Structure app with photographer's favorites on the front page
* Nav header links to home and to list of all Expeditions page

# Iteration 5

* Lightbox/zoom on photo details page, navigation from details back to gallery.
* Try details as a popup on gallery, with zoom as a popup on details. Decide whether details is modal or a separate page.

# Iteration 6

* Visitors can favorite photos.
* Add visitor favorites collection.

# ...


