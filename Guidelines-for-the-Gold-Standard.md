## Annotation Guidelines for the Gold Standard
As part of the Machines Reading Maps workflow, we need gold standard annotations created manually. To maximise their efficiency and reliability, it is important that the annotations we use in our project are created consistently, and at a very high standard.

To increase transparency and reproducibility of our work, we are sharing the annotation guidelines that we followed. They were elaborated to meet different needs in our multidisciplinary research: test and improve the machine learning pipeline and produce meaningful data from maps for humanities research.

These guidelines are not prescriptive. If you are interested in reusing our tools, you are free to follow a set of guidelines that is specific to your research goals. On the other hand, we think that sharing our annotation methodology can help other researchers to find their own approach, while also providing documentation for our workflow.

These guidelines will follow the four main steps of the annotation process: creating bounding polygons, transcribing the text, linking to external knowledge bases, and semantic types tagging.

## 1. DRAWING BOUNDING POLYGONS

Text on maps appears in many different styles, sizes and orientations, making it sometimes challenging to create bounding polygons. For this reason, Recogito offers a suite of annotation tools that are designed specifically for text on maps. You can find out more about each of the tools [in our wiki](https://github.com/machines-reading-maps/Tutorials-Newsletters/wiki/Document-view-and-annotation-tools). In this document, we will focus on three main annotation options:

**Text aligned horizontally**: if the text looks fairly straight, a good option is the basic rectangular annotation. It will enable you to create a bounding rectangle quickly and easily, but it won’t be possible to change the orientation.

**Text with a different orientation**: if the text is still on a straight line but it has a different orientation, you can take advantage of the tilted box, which enables you to draw boxes with any orientation.

**Complex shapes**: These two tools will be suitable for the majority of bounding polygons on most maps. However, there will be cases in which the words on the map have been arranged in a more complex way, to follow the course of a river or of a street, for example. In these cases, the best choice is to use the polygon tool that allows you to draw a bespoke bounding polygon, drawing each of its points/vertices.

In general, we recommend choosing **the simplest suitable tool** and avoid, for example, to use the polygon tool for very straightforward labels.

When drawing the bounding polygons around the text, it is important that all characters are ***visible within the polygon***. Consider zooming into the map during the drawing process to be sure that you are very close to the edges of the characters/numerals, but not on top of or passing through them.

Pay special attention to longer letters (such as “f” or “p” and initials).

**Overlaps**: When the text on the map is particularly dense, it is likely that the polygons will slightly overlap, but that won't affect the quality of the annotation. When possible, try to avoid including any element in the bounding polygon that is not the annotated text (like icons, building outlines, or other words), although we are aware that this is not always possible.

### How many polygons? 
Maps feature different kinds of longer text such as compound names or additional information (distance, height, capacity, etc.). We want to be able to capture the relationship between these related components, while, at the same time, creating useful and precise data for evaluating the model.

**Compound labels and grouping**: for compound labels we create one separate polygon for each word (including short words, abbreviations, or digits). All components of the same label are then recorded as part of a single unit through the grouping function. You can read more about how grouping works at the end of [this page](https://github.com/machines-reading-maps/Tutorials-Newsletters/wiki/The-annotation-interface) of our wiki. We use the numbered group option, so that we know the order of the words in a multi-word label. 

We apply the same principle when there is any other extra text attached to a place name, for example the height of a mountain or the capacity of a theatre. Each word is enclosed in a bounding polygon, and then they are all grouped together and ordered. 

**Punctuation**: Signs such as parentheses, dots, or commas are included with the word that they relate to. Do not annotate them separately.

![spacing](https://github.com/machines-reading-maps/Tutorials-Newsletters/blob/main/TutorialsImages/spacing_grouping.png)

**Text with large spacing**: Some words on maps are printed with a large gap between characters. This is usually the case for names of regions or counties that describe a large area of the map. When annotating these labels, for the purpose of evaluating and improving mapKurator performance, it is better to encase each character in a single polygon, and then group those characters together as a word. As a general rule, we annotate map text in this way when the space between characters is larger than the size of the characters themselves.

When the names with large spacing are also compound, they need a little extra element during the annotation process that is detailed below, when discussing transcriptions.


## 2. TRANSCRIBING THE TEXT

We transcribe the text exactly as it appear on the map. That includes abbreviations, capitalisation, or name spellings that my vary from current ones. The text also needs to be transcribed completely, i.e. every single word, punctuation mark, and number.

### Transcribing compound labels with large spacing
Ideally, when annotating this kind of map text, we would group the characters from each word first, and then create a higher-level group to link the words together, as we do with the regular compound labels. However, this function is not available yet in the current interface, so we need a suitable workaround. The issue is representing the space between words that disappears when all characters of a compound name are grouped together (like the space between “Saint” and “Louis” in our example). That space is crucial for the model to correctly identify the letters S A N T L O U I S and understand that it is a name made up of two separate, but linked, words. To record that space, we add a “_” sign to represent the separation between words. The sign is arbitrary, but needs to be used consistently. 

![underbar](https://github.com/machines-reading-maps/Tutorials-Newsletters/blob/main/TutorialsImages/underbar_case.png)

### Transcribing incomplete or unclear text
Especially when dealing with older maps, it is not uncommon that the text is partly obscured or hard to read. Instead of excluding these labels from our corpus, we record as much information as possible, and document the gaps using conventions for accounting for uncertainty.

**Known number of characters**: When a word on the map has any number of characters that are missing or illegible, we substitute each of them in the transcription with the sign “#”. So, for example, if a place name could be either “falter” or “salter” we will transcribe is as “#alter”. If the third character could be either an “i” or an “l” we’ll transcribe it as “#a#ter”.

**Unknown number of characters**: In some cases, it is not possible to guess exactly how many characters are unclear. When transcribing this kind of labels we will represent these more generic gaps with the double square brackets signs “[ ]”. Going back to our previous example, if all we could read of the place name were the final characters “ter” and we had no idea about the number of the characters composing the first part of the name, we would transcribe the label as “[ ]ter”.

If you feel confident in guessing what character/numeral should be inside the brackets, insert this within the brackets. To go back to our example, if you believe that the place name partly obscured on the map is indeed called Salter (and have found reliable attestation that support your hypothesis) you can transcribe the place name as [Sal]ter.

**Spacing**
TBC

**Mistakes and incorrect text**
To create reliable gold standard annotations while being philologically rigorous, it is important that no corrections are made during the transcription process. We can add clarifications in the comments field of the annotation interface. Errors and other idiosyncrasies that we find on the maps are actually very valuable pieces of information that can tell us a lot about place interpretation as well as the map making process itself.

### Transcribing outside the neatline
The task of transcribing everything on each map includes all the text that is outside the neatline, and somehow not part of the representation of the place. This kind of text may feature information about the cartographer, the printer, dates of publication, and so on. Text outside the neatline will be annotated following the same principles as those for the content inside the neatline. The words that make up a sentence outside the neatline don’t need to be grouped, unless they form a compound place name or a personal name: names with more than one word should be grouped.

### Abbreviations
Abbreviated names need to be transcribed as they appear on the map. However, the comments field in the Recogito annotation pop-up can be used to add additional information, such as the expanded names.

## 3. LINKING TO EXTERNAL KNOWLEDGE BASES

The linking process during the annotation of text on maps is still very experimental, and we are in the process of refining our guidelines around this step of the gold standard creation workflow. Different approaches are required by the different nature of each KB. Here follows a work in progress version of our guidelines that accounts for the two main external data sources that we employed during the manual annotation for the gold standard: WikiData (WD) and OpenStreetMap (OSM).

**Links to Open Street Map**: A name on the map may return multiple matches with OSM entities. For example, a street name may return positive matches with a OSM node that identifies the whole street, as well as one or more segments of its trajectory. Each of these matches would be correct, and there is not a preferable choice among them. For the creation of a useful gold standard, a link with OSM is good as long as it identifies a connection between the label on the map and something in the OSM library. It doesn’t matter which of the options is chosen and it is by no means necessary to link all the available correct ones.

**Links to WikiData**: When dealing with historical maps it is important to account for the many changes that the landscape may have undergone and that are not necessarily recorded in a resource such as OSM. For this reason, we felt the need to complement OSM with another dataset that may have more historical information and enable a more accurate representation of the chronological evolution of a place. For this purpose we chose wikidata, and created our library selected the entities categorised as "place" that fall within the boundary of our area of interest.

It is exactly the temporal dimension that makes some of the matches between place names on the map and wikidata not obvious and, prhaps, even more powerful. Links between past locations and modern places (especially buildings), or modern locations and past names and functions are not only considered correct but also encouraged. When wikidata shows two matches for a place on the map (for example an entity for a former military hospital and an entry for the boarding school it became after the war) both should be connected to the annotation. The statement we are making trough this link is not is not that the entry in wikidata perfectly identifies what is on the map, but that there an informative relationship between the two; a relationship that researchers may want to investigate further.

## 4. SEMANTIC TYPE TAGGING

Transcriptions need to be complemented by semantic tags, i.e. with selected words that identify a category. Creating tags in Recogito is very easy, just type a word in the “Add tag” area and then press the “enter” key to confirm. If you see the tag encased in a rectangle, then you have successfully added a tag to your annotation. 

each annotation should have at least two tags.
1. Type of label: the first tag should state the type of label that is annotated, if it is a unique name identifying a named entity (like the name of a hamlet or the name of a theatre) or a generic name that indicates a type of feature, such as "hospital" or "spring". In the first case, the tag "name" should be added, while in the second one the appropriate tag would be "type". For things that do not belong to either category, there is a third, more generic category called "otherText".

2. Type of feature: the second tag should tell us something about the kind of feature that has been annotated. We have identified five macro categories, and we are in the process of gathering more data in order to refine our minimal taxonomy. These are the five categories you can choose from when tagging the annotations:
area: for all county names, district names, cities, towns and hamlets. In general, this is the appropriate tag for any kind of administrative division.
street: for all street and road names, but also squares, courtyards, crescents or, basically, anything that could be used as an address.
building: for any built structure, rural or urban: palaces, hospitals, theatres, but also windmills or warehouses.
natural: can be applied to all natural features, such as rivers, hills, mountains, creeks, bays and so on.
other: we know that there are many, many things that do not fall in any of previous categories. If you feel like what you are annotating does not fit neatly in any of the four categories above, just tag it as “other”.

3. Special tags: 
You can add extra tags to focus on a particular research question. In our case study, we are interested in text outside the neatline and we mark it with the tag "outsideN".

4. Numerals?

