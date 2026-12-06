# Dear-Data
This repository documents my progress on the Dear Data assignment for Creative Coding.
## Project goals:
- Explore personal data through observation and collection.
- Develop ideas for representing data visually.
- Experiment with creative coding in Processing.
- Document my progress throughout the project.
  
## Progress log:
- Created the project folder and outlined the aims of the assignment.
- Created Dear data data collection csv.
- Created 100 columns for each data item, and rows including sound, location, loudness(1-10), and type.
- Collected 57 data items.
- Added the completed version of the sound data collection with all 100 data  items.
- Began designing and planning how data can be represented.
- Created Sound data visualisation first draft (first darft of processing sketch).
- Created and tested the second and third draft, leading to the creation of the final draft.

## Design plan:
### Initial design
Represent the sound using 100 fixed spaced out shapes, have each sound represent different categories by the different geometry of each shape, and loudness by size of each shape. The colour of each shape can represent the location of the sound (indoor or outdoor).

### Second design
Have all 100 sounds represented as lines forming the shape of a sound wave. Have each portion of the wave be a line where each line represents 1 data item. The sound will continuously loop from left to right to create a visual of the sound wave moving. There will be buttons that the viewer can press that will change the lines on the waves colour based on their category, either sound type or location.

### Third design
The third design is a radial sound wave, where the sound data is represented by the colour and length of lines that are placed on the outer perimeter of a circle in the middle of the canvas. The cicrle will rotate 360 degrees and loop to continuously have slow endless rotations. 

### Fourth design
The fourth design is the same ad the second except the peak of each sound data is connected with a thin faint line that shows clearly how the data varies from the first to the last observation, and the wave will be infront of a dark background to make the colours of the wave stand out more.

### First draft design choice
The first draft aims for the second design and the focus of the  draft is to get the foundations down. The first draft loads the sound observation from my CSV and uses loudness to control the height of the vertical lines of the wave. It also establishes my SoundData class and object arrary.

### Second draft
The second draft is the same as the 1st except colours are used to show the type or location of each individual sound data. Pressing T changes the visualisation to show type and pressing L changes the visualisation to show location. Draft 2 introduces movement to the wave and loops however it does not move as expected yet.

### Third draft
The third draft adds a legend to associate the colour with their sound type or location depending on what has been selected. This draft also uses NSB colour mode to give categories different colours. Movement still has not been fixed.

### Final draft
The final draft is where the visualisation goes from the second design to the fourth design with a dark background added and thin lines connecting data items making it look like a flowing ribbon. It introduces a 20 second animation loop, giving the wave a smooth animation and seamless transition between each loop, the colour palette has also been adjusted to make each category stand out more, making it easier to read.

## Tools
- Processing
- GitHub




