This document explains the subset of annotations according to the W3 Web Annotation Data Model, that our platform's backend supports. This document will be updated parallel to the progress in backend.

The document will take each part of an annotation and explain the restrictions we have. The actual annotations with these restrictions should be generated according to the W3 Web Annotation Data Model, which you can find in the references of this document. Also, for ease of use, I added related section numbers from the document to refer to, when possible.

# 1. Body
We support annotations with no body. If there is a body, it should be an array of TextualBody objects(3.2.4.) or Image type External Web Resources(3.2.1, 3.2.2.). These types will be used to annotate objects with text and image respectively in our platform.

Note that even if we will not be using these in our platform, the backend annotation data model supports all External Web Resources with single or no language.

# 2. Target
As targets, we only support Specific Resources(4.).

We support  Fragment Selectors(4.2.1.), XPath Selectors(4.2.3.) and Text Position Selectors(4.2.5.). We also let this selector be refined by one selector. This second selector can be one of the listed types.

For annotations in Actopus, we will use the model this way:

* There will be exactly 1 target per annotation.
* The target's IRI('source' field) will be the URL to the web page of the object the user is annotating. For an event, for example, it will be http:/..../events/:eventid
* The target's selector will be of type XPathSelector and will select the annotated part of the object(description, images, artists, location).
* The selector that refines the target's selector will be a Text Position selector or a Fragment selector that acts on text or image.


# 3. References
* [Web Annotation Data Model](https://www.w3.org/TR/2017/REC-annotation-model-20170223/#range-selector)
* Document to consult for body formats: http://www.iana.org/assignments/media-types/media-types.xhtml
* Document to consult for body languages: https://www.w3.org/International/articles/language-tags/
* Document to consult for fragment selectors: http://www.w3.org/TR/media-frags/