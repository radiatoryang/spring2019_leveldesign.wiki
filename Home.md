- Unreal Engine 4 tutorials: https://www.raywenderlich.com/unreal-engine
- Slack general is ``#g162_leveldesign``, submit homework in ``#g162_leveldesign-hw`` channels
- Projects and Blueprints from lecture: browse this github, maybe clone or download it https://github.com/radiatoryang/spring2019_leveldesign

***

# due dates for the rest of the semester:
- May 6: playtest next week
- May 13: "process presentation" due on last day of class (+ there may or may not be a surprise on May 13th...)
- May 20: "portfolio page" due one week after last class

## May 13: process presentation (due in-class)
- one per project
- in 7 slides / 7 minutes, summarize the story of your design process
	- how did the project begin, your initial design goals
	- major challenges / decisions / milestones along the way
	- in what ways did it work or not work? what did you learn?
- reuse, edit, and consolidate slides / materials from before
- upload the PDF to ``#g162_leveldesign-hw14``... you will present off my laptop for speed / convenience

## May 20: portfolio page (due at 11:59pm EST)
- one per student
- make an online portfolio page (or upload a PDF) with the following:
	- 2+ hi-resolution screenshots (1080p+) from inside the level<br />
Unity: use [ScreenCapture.CaptureScreenshot](https://docs.unity3d.com/ScriptReference/ScreenCapture.CaptureScreenshot.html) or [Instant Screenshot](https://assetstore.unity.com/packages/tools/instant-screenshot-24122) // Unreal: use [High Resolution Screenshot Tool](https://docs.unrealengine.com/en-us/Engine/Basics/Screenshots)
	- layout overview diagram, with labeled critical path and major setpieces (annotate a screenshot or sketch a floorplan)
	- short video (3-5 minutes) embed or link, demoing the level... narrate the design and process aloud, give us a tour
	- 1+ paragraph description and 1+ paragraph about process... undergrads: 250 words and 1 citation, grads: 500 words and 2 citations... _(did you take notes on the readings?...)_
       
- (note: if this is your capstone or thesis, you should be doing all of this already anyway)

***
***

# week 12 homework, due April 29

### btw we have 2 weeks of class left
- I'll detail the final project deliverables next week
- it'll be due a week after the last day of class (last day: May 13... due date: May 20)

## read: GDC 2010, What Happened Here: Environmental Storytelling by Mattias Worch / Harvey Smith
- PDF: http://www.worch.com/files/gdc/What_Happened_Here_Web_Notes.pdf
- Video: none (sorry, blame GDC)
- submit reading notes to ``#g162_leveldesign-hw12``

## continue iterating on your final project
- BE READY TO PLAYTEST (that is, DON'T BREAK YOUR LEVEL / BUILD)

## make an environmental storytelling scene
- based on the reading, make a simple scene in your final project that tells some kind of environmental story
- submit an in-editor screenshot to ``#g162_leveldesign-hw12``... and don't tell us what the story is... instead, we will try to guess your story in class!

***
***

# week 11 homework, due April 22

## read or watch: "Level Design Workshop: How To Light A Level" by Robert Yang
- video: https://youtu.be/09r1B9cVEQY?t=1651
- slides: https://twvideo01.ubm-us.net/o1/vault/gdc2018/presentations/Yang_Robert_LevelDesignWorkshop.pdf
- post reading notes to ``#g162_leveldesign-hw11``

## keep working; but also do a re-lighting pass on your level
- re-light at least 1-2 rooms or areas in your project using some of the concepts from the talk
- in Unity or UE4, most of your lights should be set to STATIC and you should rebake your lighting (or else your game will run very slow)
- in ``#g162_leveldesign-hw11`` post an annotated in-editor screenshot from your project, and label the parts in Photoshop:
    - what is the critical path / objects that you want the player to notice?
    - what are the key lights, fill lights, and rim lights? what direction are they pointing, and why?
    - what kinds of light colors are you using, and why?

### more advanced lighting resources
- if you get lots of seams or dark splotches or bugs, you need to fix your lightmap UVs on your meshes
    - UE4: https://docs.unrealengine.com/en-us/Engine/Content/Types/StaticMeshes/LightmapUnwrapping
    - Unity: https://docs.unity3d.com/Manual/LightingGiUvs-GeneratingLightmappingUVs.html
- look at the lighting breakdowns in this Polycount thread "Learning Lighting Art" to understand how complicated lighting rigs can be: https://polycount.com/discussion/comment/2614707/#Comment_2614707 (and keep scrolling)

# week 9 homework, due April 15

## no class on April 8 or April 10 (Robert is in Berlin)

## read or watch: “Modular Level Design of Fallout 4” (GDC 2016)
- PDF slides: https://www.slideshare.net/JoelBurgess/gdc-2016-modular-level-design-of-fallout-4
- video talk: http://gdcvault.com/play/1023202/-Fallout-4-s-Modular
- submit your notes to ``#g162_leveldesign-hw09``

## make (or modify) some models for your art pass
choose one:
- model a **hero prop** (unique gameplay-critical setpiece object / landmark that's important to the whole level)
- OR model a **modular kit**  (1 floor tile, 2 wall variants, 1 ceiling tile) to use in your level

in ``#g162_leveldesign-hw09``, upload 2 images: 
- 1 screenshot from modelling tool of your model, WITH WIREFRAME OVERLAY
- 1 screenshot from UE4 that shows the models imported into the scene

keep this in mind:
- **USE THE ART PASS PLANNING / REFERENCE RESEARCH YOU ALREADY DID**
- make sure you model ON THE GRID / get the scale right... at 50% point, make a test-export to UE4 to make sure it looks OK
- spend 1-3 hours in Maya or Blender, google a tutorial if you're doing something complicated... **just do your best, even if you're not an """artist"""**
- if you don't trust yourself to model something from scratch, you can get free models from [Turbosquid (high poly)](https://www.turbosquid.com/) or [Google Poly (low poly / random 3D scans)](https://poly.google.com/) and then modify them in Maya or Blender to get your desired result
- modular pieces should be more detailed than a cube: I should be able to guess what it's made of / what kind of architecture it is, just from the shape and surface details... [read more advice / process for modular sets here](http://www.philipk.net/tutorials/modular_sets/modular_sets.html)

***
***

# week 8 homework, due April 1

download and install Maya 2018+ for a quick "intro to Maya" review / primer next week... you can get it for free with your @nyu.edu e-mail here: https://www.autodesk.com/education/home

read this two-part article on env texturing, and post reading notes in ``#g162_leveldesign-hw08``
- https://environmentart.wordpress.com/2016/06/13/texturing-values-for-environments-part-1/
- https://environmentart.wordpress.com/2016/06/25/texturing-values-for-environments-part-2/

come up with your final project plan!
- work on a BFA Capstone or MFA Thesis or art pass your midterm blockout to completion
- you can work in groups of 1-4 people
- ideally you know what you want to do by Wednesday, March 27

make an art pass plan for final project (if group project, make one plan together)
- this will consist of **3 large JPGs** (3K+ pixels width / height) uploaded to ``#g162_leveldesign-hw08``
- **JPG 1: MOODBOARD of 20+ images...** include reference of real-world location, evocative concept art, color palettes, lighting references, movie stills, etc [example: MOODBOARD](http://i.imgur.com/JkvL6Zl.png) [example2: MOODBOARD](https://us.v-cdn.net/5021068/uploads/editor/q1/1pq0t85k9ec3.jpg)
- **JPG 2: STUDY architectural photo or concept art** into modules and props... outline shapes, tiling patterns, modular props, unique props [example: STUDY](https://www.chrisalbeluhn.com/visually-appealing-building-guide) [example2: STUDY2](http://i.imgur.com/4dgwQ0J.png)
- **JPG 3: ASSET LIST** with every prop and asset you'll want to make, be very thorough... list every wall, door, light fixture, chair, rock, tree, etc., and reference for each item should be included somewhere (eg. if you want a door, you need a picture of the door) [example: Asset List](http://i.imgur.com/hLDC7au.png) ... you can use more than 1 JPG if you want

***
***

# week 7 homework... midterm due March 18 + due March 25th
- March 18: (spring break, no class all week) **midterm progress check-in due:** upload 1+ screenshots of your level in UE4 to show your progress in ``#g162_leveldesign-hw07``
- March 25: midterm deliverable is due, upload 2 files to ``#g162_leveldesign-mid``
   - **slide presentation PDF of process / decisions**
       - 10 slides maximum
       - show all the materials and research and sketches and screenshots, show us your process
       - add short text descriptions to explain what is on each slide
   - **short walkthrough demo video**... this does NOT have to be fancy, you can just record in UE4 with OBS https://obsproject.com/
       - 5 minutes maximum
       - include audio commentary: what was your design process? what would the player do here? how does this puzzle or interaction work? why did you put ___ there? help us imagine the experience and intent
       - upload to a public or unlisted or password protected URL

***

# week 6, iterate on blockout (due March 11)
- read Form, Space, and Order ch. 6 on Classical / Renaissance theories of proportion (read the whole PDF uploaded to the Slack)... **upload reading notes to ``#g162_leveldesign-hw06``** (upload ~1 page of notes + a screenshot or sketch from the reading)
- **upload 1-2 UE4 screenshots of your progress to ``#g162_leveldesign-hw06``**
    - revise blockout, iterate blueprint scripting
    - aim for "alpha" blockout (gameplay/interaction complete) next week, **be ready to playtest**

***

# week 5 - iterate on midterm floorplan and begin blockout
- revise your floorplan (modify your existing sketch, or re-draw it entirely on a new page) based on feedback from classmates and Robert
- begin grayboxing your level; aim to graybox 50-100%, spend at least 5-6 hours... you don't have to finish your blockout, but do try to get to the 50% mark... if it's taking too long, then CUT ROOMS AND SCOPE DOWN
- try to prototype your level's unique gameplay mechanic in BP (is it collectibles + items? is it button + door? an elevator? a train? a monster? what?)... you might have to look up a tutorial to do that
- no reading this week; you'll have a lot to do in UE4 already
- OPTIONAL: look at this automatic sliding door blueprint tutorial (but via different methods than the one we made in lecture): https://wiki.unrealengine.com/Blueprint_Automated_Door_Tutorial

### deliverables due before class on March 4th
- upload a photo of your revised floorplan sketch to ``#g162_leveldesign-hw05``
- upload a screenshot of your level blockout in UE4 to ``#g162_leveldesign-hw05``
- upload a screenshot of some NEW Blueprint code to ``#g162_leveldesign-hw05`` (it should be a new feature or puzzle or mechanic you're attempting to prototype, based on what we've learned in class... **it should be NEW code that you wrote yourself, or code that you're practicing from a tutorial**)

***

# week 4 - begin midterm planning
- read Francis Ching, Form Space and Order ch. 5 on Circulation (see PDF in Slack)... it's mostly pictures, don't worry
- begin work on midterm project
    - pick a real-world location; find the REAL floorplan (on internet or Google Maps?) or sketch as best as you can
    - make a moodboard with 10+ photos of the real-world location
    - conceptualize an experience goal + a game mechanic that isn't just walking / looking
    - then draw 5 partis and 1 layout (with critical path / gameplay objects labeled) *ON PAPER*, and *adapt* the real-world location (don't copy it! instead, study and adapt!)
    - we will do pinup critiques of your paper drawings on Monday!

## deliverables due on Feb 25
- upload reading notes to ``#g162_leveldesign-hw04``
- upload photos of your site research (floorplan, moodboard) to ``#g162_leveldesign-hw04``
- bring paper sketches to class for pinup critique

***
***

# week 3 - think about pacing + make a level with a mechanic, due Feb 20 (no class on Feb 18)

## reading: GDC China 2012 presentation on Pacing
- slides PDF are on the Slack
- the slides talk a lot about "White Forest Inn" in Half-Life 2: Episode Two... you might want to watch a video to see what that's about: https://www.youtube.com/watch?v=p5cyIu01YF4
- submit reading notes to ``g162_leveldesign-hw03``

## make: a short level where we move around and collect items
- practice the entire process, all in one go:
     - think of an experience goal
     - sketch 5 partis to get your mind moving
     - sketch a layout (maybe use a different color pen for collectible placement)
     - blockout in UE4, get it playable... aim for **3-5 minute gameplay time**
- try to do everything in less than 5 hours, altogether; scope out your time!!!
- submit 1 UE4 viewport screenshot to ``g162_leveldesign-hw03``
- we will playtest each others levels next Wednesday

# week 2 - intro to UE4, due Feb 11

## reading: GDC China 2012 presentation on Layout
- download the slides PDF from the Slack... there are no slide notes unfortunately, and some of the slides are broken, but do your best to interpret
- submit reading notes in ``#g162_leveldesign-hw02`` ... confused by any of the slides? MAKE A NOTE TO ASK ABOUT IT ON MONDAY!!!

## make: First Person player object blueprint in Unreal Engine 4
- you got a paper copy in lab period, or download the PDF from the Slack
- when you are done, you do not need to submit anything, but make sure you use it to WALK AROUND YOUR GRAYBOX

## make: graybox/blockmesh one of your layout drawings from week 1
- based on feedback, update your layout drawing
- try to blockout the layout as best as you can
- it doesn't have to be "gray"... use at least 2 different materials, maybe one Floor material and one Wall material?
- IMPORTANT: pay attention to scale! add the fake human scale references I uploaded on Monday!
- submit a zoomed-out screenshot (from the UE4 editor) of your level in ``g162_leveldesign-hw02`` (fly above your level, look down, and take a screenshot)

***
***

![](https://cdn-images-1.medium.com/max/1600/1*4XvbmSJOS1reNuJL3O5nvw.jpeg)

# week 1 - intro to level design

## reading: "Reading Architecture: Column and Wall" by Erika Naginsky, from Harvard EdX course "Architectural Imagination"
- watch the whole video posted in ``#g162_leveldesign``
- post "reading notes" in ``#g162_leveldesign-hw01`` (photo of handwritten notes, or upload typed document)...<br/> **your notes must include:**
     - important terms, phrases, or ideas from the video, in your own words (100+ words)
     - sketch 1 drawing from the video, or if typing notes then paste 1 image from the video
     - 1 question about the video that you want to ask me or your classmates
          - what parts do you love or hate? (+ write the timestamp!)
          - what parts do you want to know more about? (+ write the timestamp!)
          - if the video was confusing, which part was confusing? (+ write the timestamp!)

## design: practice lots of level layout sketches
- think of three (3) player experience goals for a first/third person game ("scary", "make player feel ____", "make player confused in a good way", "feel like a prison", "feel like central park", etc.)
- **for each experience goal**, do a set of drawings **ON PAPER**...
     - sketch 5 parti diagrams to warm up (spend 10-30 seconds for each diagram)
     - spend 10-15 minutes to sketch 1 "good layout" and 1 "bad layout" (top-down floorplan line drawings)
          - draw the player's critical path (or label with numbers?)
          - verticality or height difference (stairs, ramp)
          - vary line width / line weight / line thickness
          - share at least one wall between rooms
          - label entry, exit, powerups, goal, button
- bring all paper sketches to class next week
- in ``#g162_leveldesign-hw01``, post 1 zoomed-out photo of all the paper sketches together

## if you are serious about level design, you should get a sketchbook for this class
I recommend a cheap 9x12 inch 100 page newsprint pad (~$5 USD) for sketching

## prepare: install Unreal Engine 4.21.x
- if you haven't already, download and install, see if it runs on your computer (you should've done this already though)
- if you have an older version, then update