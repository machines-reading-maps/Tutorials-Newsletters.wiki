## Annotation Guidelines for the Gold Standard
As part of the Machines Reading Maps workflow, we need gold standard annotations created manually. To maximise their efficiency and reliability, it is important that the annotations we use in our project are created consistently, and at a very high standard.

To increase transparency and reproducibility of our work, we are sharing the annotation guidelines that we followed. They were elaborated to meet different needs in our multidisciplinary research: test and improve the machine learning pipeline and produce meaningful data from maps for humanities research.

These guidelines are not prescriptive. If you are interested in reusing our tool, you are free to follow a set of guidelines that is specific to your research goals. On the other hand, we think that sharing our annotation methodology can help other researchers to find their own approach, while also providing documentation for our workflow.

These guidelines will follow the three main steps of the annotation process: creating bounding boxes, transcribing the text, and linking it to external knowledge bases.

## 1. DRAWING BOUNDING BOXES

Text on maps appears in many different styles, sizes and orientations, making it sometimes challenging to create bounding boxes. For this reason, Recogito offers a suite of annotation tools that are designed specifically for text on maps. You can find out more about each of the tools in our wiki. Here, we will focus on three main options, and their related tools.

**Text aligned with the map main lines**: if the text looks fairly straight, a good option is the basic rectangular annotation. It will enable you to create boxes quickly and easily, but it won’t be possible to change the orientation.

**Text with a different orientation**: if the text is still on a straight line but it has a different orientation, you can take advantage of the tilted box, which enables you to draw boxes with any orientation.

**Complex shapes**: These two tools will be suitable for the majority of bounding boxes on most maps. However, there will be cases in which the words on the map have been arranged in a more complex way, to follow the course of a river or of a street, for example. In these cases, the best choice is to use the polygon tool that allows you to draw a bespoke bounding box, drawing each of its points/vertices.

In general, we recommend choosing **the simplest suitable tool** and avoid, for example, to use the polygon tool for very straightforward labels.

When drawing the bounding boxes around the text, it is important that all characters are  in the box. Pay special attention to longer letters (such as “f” or “p” and initials), and consider zooming into the map during the drawing process.

**Overlaps**: When the text on the map is particularly dense, it is likely that the boxes will slightly overlap, but that won’t create any problem. When possible, try to avoid including any element in the bounding box that is not the annotated text (like icons or other words), although we are aware that this is not always possible.

### How many boxes? 
Maps feature different kinds of longer text such as compound names or additional information (distance, height, capacity ect). We wanted to be able to capture the relationship between the components, while, at the same time, creating useful and precise data for the evaluation of the algorithm.

**Compound labels**: for compound labels we create one separate box for each word (including small particles such as “of” or “at” or digits). All components of the same label are then recorded as part of a single entity through the grouping function. You can read more about how grouping works here. We use the numbered group option, so that we know what is the order of the words in the label. 

We apply the same principle when there is extra text attached to a place name. Each word is enclosed in a bounding box, and then they are all grouped together. 

**Punctuation**: Signs such as parentheses, dots or commas, are included with the word immediately preceding (or following).

![spacing](https://github.com/machines-reading-maps/Tutorials-Newsletters/blob/main/TutorialsImages/spacing_grouping.png)

**Text with large spacing**: Some words on the map are printed with a larger gap between the characters. This is usually the case for names of regions or counties, that are supposed to cover a large area of the map and still be readable. When annotating these labels, for the purpose of evaluating and improving mapKurator performance, it is better to encase each character in a single box, and then group them. As a general rule, we annotated map text in this way when the space between characters was larger than the characters themselves.

When the names with large spacing are also compound, they need a little extra element during the annotation process that is detailed below, when discussing transcriptions.


## 2. TRANSCRIBING THE TEXT

Transcribe the exact text in bounding boxes or bounding polygons. Please **follow the same form as it appears** either in lower or upper cases.


(temporary) Hierarchy grouping 
![underbar](https://github.com/machines-reading-maps/Tutorials-Newsletters/blob/main/TutorialsImages/underbar_case.png)


## Linking to external knowledge bases

TBA