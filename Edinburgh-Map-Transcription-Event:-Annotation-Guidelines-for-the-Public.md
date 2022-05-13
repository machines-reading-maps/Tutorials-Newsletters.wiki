# Annotation Guidelines for the Public

**Objective**
<img src="https://github.com/machines-reading-maps/Tutorials-Newsletters/blob/main/TutorialsImages/model_annotation.jpg" align="right" height="250">
Our goal is to annotate all the labels that appear on this historical map of Edinburgh, including both words (like place names) and numbers (like distances or heights). This is how an annotation should look: a box is drawn around each word of a label, then tags are added, and, when possible, a link to an external resource is found. 

We will explain in more detail how to use the platform for this transcription event in the following steps.

**Important**: Remember to refresh the page often, to see the work of the other users appearing in real time on the map, so we avoid duplication of effort. 

## BEFORE WE START
Please, create a free account on Recogito at: https://recogito.uksouth.cloudapp.azure.com then access the map of Edinburgh clicking on this link: (link)

To facilitate the transcription process, the map has been divided into segments.

## STEP ONE: CREATING BOUNDING BOXES
Select the most appropriate drawing tool from the menu on the right. To annotate text, we would recommend using the straight box or the tilted box. 

<img src="https://github.com/machines-reading-maps/Tutorials-Newsletters/blob/main/TutorialsImages/tilted.gif" width="350" align="left">

For more complex shapes, you can use the polygon drawing tool. In general, the simplest box is always preferred. You can find more information on the various drawing tools [here](https://github.com/machines-reading-maps/Tutorials-Newsletters/wiki/Document-view-and-annotation-tools). 

TIP: be sure to enclose all the relevant letters in the box, and, if possible, try not to include anything else (like tree icons or other symbols). It’s ok if these are in the background ‘behind’ the text, but eliminating extra features beyond the text characters is best.

## STEP TWO: TRANSCRIPTION
The annotation pop-up has a “transcription” field. Here is where you are supposed to write the word that you are annotating from the map. Please, transcribe the word exactly as you see it, even if it is an abbreviation, or if the current name may have changed. Use upper or lowercase as they are printed on the map. This information about former names is actually very interesting to us. 
<p align="center">
<img src="https://github.com/machines-reading-maps/Tutorials-Newsletters/blob/main/TutorialsImages/transcription.png"  height="250">
<p/>

If you want, you may add the unabbreviated name in the “comment” field, but you don’t have to.

## STEP THREE: GROUPING (OPTIONAL)
<img src="https://github.com/machines-reading-maps/Tutorials-Newsletters/blob/main/TutorialsImages/group.gif" align="right" height="300">If the label is made of two or more words (for example “Royal Hospital”), you can encase them in a single box. This would make the annotation quicker. But if you have some extra time, it would be even better if you could create a box for each word (one for “Royal” and one for “Hospital”), and then join them using the grouping feature. If you group the tags, ideally, please always start from the first word (in our example: "Royal") and then tick the "ordered" option. 

You can read more about how to group annotations at the bottom of [this page](https://github.com/machines-reading-maps/Tutorials-Newsletters/wiki/The-annotation-interface), or look at the brief animation on this page.

## STEP FOUR: TAGS
The annotation pop-up has a field for tags. Creating tags is very easy, just type in the “Add tag” area and then press the “enter” key to confirm. If you see the tag encased in a rectangle, then you have successfully added a tag to your annotation. In this event we ask you to add only one tag to each annotation, related to the kind of place or object the text is describing or naming. Please, select one option from this list of five:

* AREA: <img src="https://github.com/machines-reading-maps/Tutorials-Newsletters/blob/main/TutorialsImages/tagArea.jpg" align="right" width="120">for all county names, district names, cities, towns and hamlets. If it is an administrative division or a populated settlement, “area” is the tag for you!
* STREET: <img src="https://github.com/machines-reading-maps/Tutorials-Newsletters/blob/main/TutorialsImages/tagStreet.jpg" align="right" width="120">use this tag for all street and road names, but also for squares, courtyards, crescents or, basically, anything that could be used as an address.
* BUILDING: <img src="https://github.com/machines-reading-maps/Tutorials-Newsletters/blob/main/TutorialsImages/tagBuilding.jpg" align="right" width="120">use this tag for any built structure, rural or urban: palaces, hospitals, theatres, but also windmills or warehouses.
* NATURAL: <img src="https://github.com/machines-reading-maps/Tutorials-Newsletters/blob/main/TutorialsImages/tagNatural.jpg" align="right" width="120">this tag can be applied to all natural features, such as rivers, hills, mountains, creeks, bays and so on. 
* OTHER: <img src="https://github.com/machines-reading-maps/Tutorials-Newsletters/blob/main/TutorialsImages/tagOther.jpg" align="right" width="120">we know that there are many, many things that do not fall in any of these categories. What about farmland? Mines? Cemeteries? If you feel like what you are annotating does not fit neatly in any of the four categories above, just tag it as “other”. It may sound too generic, but it is still very useful to us to know that it does not belong to any of the other categories. So, don’t be shy with the “other” tag! 

TIP: If there is anything you are not sure about, and you want to flag the annotation to the attention of the organisers, you can add the special tag "CHECK".

TIP: Recogito will autocomplete the tag when you start typing one of the words listed above.

## STEP FIVE: GEOTAGGING
If you have annotated a unique feature (like a street name or a named building), after you transcribe the label you can link it to an external resource such as WikiData or OpenStreetMap by clicking on the “geotagging” option. More information on how to use the geotagging can be found [here](https://github.com/machines-reading-maps/Tutorials-Newsletters/wiki/Geotagging). 

<p align="center">
<img src="https://github.com/machines-reading-maps/Tutorials-Newsletters/blob/main/TutorialsImages/strand.jpg" width="500"/>
<p/>

When you click on “geotagging”, the interface tries to match the text in the transcription field with a record on its internal library of places. It is very likely that you will have multiple options to choose from. This is due to two main reasons:
* a) The nature of data in Open Street Map. A street name, for example, may appear as a generic centre point (called "node"), as well as a line (called "way"). In many cases, a line has even more than one segment. Choosing any of these options would be correct, and very useful. You can always add more geotags, as long as they are all relevant. Just click again on the "geotagging" button.
* b) The names of buildings or streets have changed. They may have been destroyed during the war, renamed for political reasons, repurposed, or moved to a different location. In these cases, it is possible that we have more than one record for the same object: one for its former, historical status, and one for its current one. You can choose the option that seems more suitable to you, or add more geotags and record all options.

If you are unsure about the correct match, or if you can’t find any link in our external resources, feel free to ignore the geotagging option.

TIP: Records for historical places in WikiData are often marked by words like “former”, “disappeared”, “disused” and so on.

## FAQ
**What if I made a mistake?**
You can delete each component of the annotation (tags, transcription and geotagging) separately, clicking on their bin icons. You can also delete the entire annotation and start from scratch, if you prefer.

**What if I see that someone else has made a mistake?**
If you believe that someone else has made a mistake in their annotation, you can leave a comment. Please, remember to be kind, and leave a comment only if it is actually useful to improve the outcome of the project. You can also add the tag “check” in the tags field, and one of the administrators will examine the annotation.

**Are annotations anonymous?**
Each annotation has an author and a time stamp, and it shows the username of the person who created it.

**What if I am not sure about one or more steps of the annotation?**
Feel free to create incomplete annotations. They are still much more useful than having no annotations at all! If you are in doubt about something, you can also add the tag “check” in the tags field.

**Is a farm a building or an area?**
The OS maps, like all maps, are full of features that are difficult to define, and should be analysed on a case by case basis. This would go way beyond the scope of our project so, as a rule of thumb, we think that farms should be annotated with the tag “area”.

**If there is some additional text, like a building’s capacity, should I group it with the building’s name?**
Yes, please, if some additional text refers specifically to an entity like a building or an area we would be grateful if you could associate this information with the name through the grouping feature (see STEP FIVE). 

**What are we going to do with the data after the event?**
The data will be made freely available for download from the NLS Data Foundry. We also plan to make the data searchable through an interactive web-mapping viewer on the NLS website. The data will also be used by the Machines Reading Maps project to refine and improve on their tools for text recognition from OS historical maps, hopefully allowing the wider automatic recognition of text from OS 25 inch maps.




