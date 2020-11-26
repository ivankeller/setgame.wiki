This is a side project I've been working litle by litle for a few years...  
  
## Goal 

The final goal is to build an application that plays [Set game](https://en.wikipedia.org/wiki/Set_(card_game)).   
The input is a photo of a board of 12 (or more) cards like this one:  
<img src="https://user-images.githubusercontent.com/8144090/98802392-8d633600-2413-11eb-96a3-14331dae4dd6.jpg" width=400> 

The output is the identification of a "set" of three cards or all the possible sets in this board, according to the rules of the game:  
<img src="https://user-images.githubusercontent.com/8144090/98802503-b5529980-2413-11eb-887b-626108971137.jpg" width=400>

It's mainly a computer vision task: segment and recognize the cards.  
Then, finding the sets it's easy using brute force since the number of possible sets is relatively small.  

## Segment the cards from image of board
The method to segment the individual cards from the image of a board of cards is explained [here](https://github.com/ivankeller/setgame/blob/master/setgame/notebooks/segmentboard_demo.ipynb).

## Annotate the individual images of cards
I made a [setcard_annotator](https://github.com/ivankeller/setcard_annotator) tool to make annotation of individual card image easier.  
It allowed me to annotate 10 images per minute, less than half an hour for the 228 image data set.  
For each card example we get the labels as a json file.   
For example the following image `IMG_20170518_204728_0.jpg`:   
<img src="https://user-images.githubusercontent.com/8144090/98828574-869aea00-2438-11eb-861a-0946ac64fa9d.png" width=200>   
gets the labels for each attribute in the file `IMG_20170518_204728_0.json`:  
```
{
    "number": "1", 
    "color": "green", 
    "shape": "oval", 
    "shading": "open"
}
``` 
## Image augmentation

## Training the classifier


