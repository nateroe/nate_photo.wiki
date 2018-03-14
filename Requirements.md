# Overview
The overall goal is to create a photography website to showcase a single photographer's work.

## Goals

### Pre-Release

* Import photos and a selection of EXIF data.
* As much as possible, try to derive all admin info from the EXIF so that the photos themselves are the source of the site's structure. Ideally there is nothing for the photographer to edit -- instead, edit in Lightroom and re-upload.
* The photographer can easily replace photos by re-uploading. Many photos may be replaced at once. Replacing a photo replaces the image resources at all sizes and also updates all EXIF info. (For purpose of replacement, a photo is the same as an existing photo if it has the same original filename and the date/time taken is the same. 
* On the server, many sizes of each image are created during import and stored so that the client can request the size closest-to-appropriate for on-screen display.
* The front page displays a collection the photographer's most recent favorite photos (by EXIF rating).
* Display individual photos, with a pre-defined selection of EXIF-extracted data.
* Display a single photo full-screen without decoration.
* Display galleries of photos, essentially the results of a search. "Photographer's most recent favorites" is a gallery. 
* A gallery scrolls endlessly and only loads a few images at a time.
* Display a list of expeditions ordered by date or by location. Each expedition automatically highlights its highest-rated photos. 
* Visitors cannot comment. There is no comment system.
* Display a download link with each photo for viewers to download a high-res copy of the photo (at first, 2048px)
* The photographer can easily import photos in bulk.

### Near Term

* Visitors can favorite photos, anonymously without an account. Use a long-lasting cookie or otherwise make an simple attempt to prevent anonymous double-favorites. 
* The same cookie is used to count "unique" visits.
* Using a photo's location information, link to or embed Google Maps to show the location.
* Display any gallery of photos full-screen without decoration as a slideshow.
* A photo may depict zero, one, or more species (taxonomy data).
* Display a tree of life. Every taxon of any rank links to a collection of photos based on the taxonomy data.

### Longer Term

* Visitors may optionally create an account, in which case any previous anonymous favorites are rolled into the account.
* Account creation requires email verification. Handle "this is not my email address" use case, no login without verification. Email use statement is photographer-configurable (is it only used for password recovery or is it also used for announcements.)
* Visitor accounts can be flagged "friends and family" by the photographer.
* Individual photos and entire expeditions may be flagged "friends and family" which restricts visibility to logged-in visitors so flagged.
* When viewing individual photos, "friends and family" may download full-res (other accounts or anonymous viewers restricted to 2048px)
* The photographer can send announcements to all registered, opt-in users, optionally restricted to those flagged "friends and family".
* Other top-level collections are: expeditions, taxonomy, location, and tags.
* The photographer may freely choose which Expedition photos to highlight regardless of rating.

