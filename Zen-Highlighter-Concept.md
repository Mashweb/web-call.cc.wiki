# Highlighter Concept
Updates: 3/26/2021
* Key ideas:
   * We are not stuck with the search capabilities of the document provider or the browser
   * We can search documents from multiple sources at the same time
   * We are interested in sentences or paragraphs, not just words
   * Search understands the DOM structure, not just plain text
   * Can augment with domain-specific search capabilities, e.g. chemistry, biology, computer science
* Scenario:
   * Grab some web pages and drop into Zen Highlighter page
   * Web pages (documents)  are displayed as thumbnails with the active one differentiated from the others
   * Specify complex search criteria
      * Words and logical operators
      * Possibly with stemming and other capabilities behind the scenes
      * Hit the search button
   * Sentences in the documents that match the criteria are highlighted
   * Next/previous buttons to jump to highlighted sentences
* Operations on highlighted sentences:
   * Can un-highlight uninteresting sentences
   * Can add the next or previous sentence to highlighting 
   * Can highlight sentences manually by clicking on a sentence
   * Can add a comment to a sentence
   * Can click one or more sentences and "get more like this" to expand the search
* Operations on documents:
   * Can extract all highlighted sentences
   * Can do DOM operations like create an outline of the headings and highlight those that contain highlighted sentences
   * For documents that don't use headings, can construct effective outline based on DOM  structure
   * Can hide and unhide sections 
   * Can pull in linked documents and search them with same criteria
* Paragraphs
   * Can have all of the same capabilities for paragraphs instead of sentences (and might even be easier)
   * Can do DOM aware operations like get intro paragraph and/or closing paragraph for every section
