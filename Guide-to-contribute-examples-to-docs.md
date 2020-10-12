Everybody is very welcome to contribute examples to the docs, which will occur here: https://manimce.readthedocs.io/en/latest/examples.html
## How examples should look like
For new contributors, having straight forward examples is a very good resource for quickly learning manim.

Therefore, here are some guidelines for creating the examples (these are currently ideas from me (@kolibril13), so please give feedback, and feel free to update this list:
* Examples can be organized into chapters and subchapters
* Examples should be ready to copy and paste for use
* Examples should be as minimal as possible and easy to understand
   * when you create examples, the beginning of example chapter should focus on only one functionality. When it is a very simple functionality, then maybe two or three in one example. 
   * as soon as simple functionalities are explained, the chapter can also include more complicated examples, and show how functionalities work together in context.
* When adding an example, you don't add the `from manim import *` statement, this will be done automatically. #TODO: If it will be also shown on the docs is still under discussion.
* There should be a balance of animated and non-animated examples.
    * as manim is there to make animations, we should, of course, include lots of animated examples.
    * **However** lots of examples (like the size of a plot-axis, making an area, annotation stuff, setting opacities, making texts) will also work very well as images. For people that read the docs, it will be a lot more convenient to look at an example and immediately see what they want to see, instead of having an animation, that has also the time component and therefore one more abstraction level. So animations should be avoided when they are not necessary. 
* Examples should not have uncommented code or comments in the code -> Explanations should be added outside the example code
* Please make sure that the examples run on the current master of manim community when you contribute an example.
* As soon as version 0.1 of manim is released, the docs will be a snapshot of that version. Examples contributed after the release will only be shown when the next version of manim is released #TODO: Still in discussion
## How examples are structured:

Here is a first overview of how the examples will be structured.
When you want to work on something, or when you have an open pr on an example, please add your name to these brackets -> []. When your example is merged, please replace your name with an [x] to indicate that the example is now in the docs.
 
* Shapes
* Annotations
    * Arrows [ ]
        * Image: How to use arrow tips
        * Image: How to use vectors 
        * Image: How to use curved arrows 
        * How to scale arrow tips while also scaling the arrow tip
    * Braces [ ]
        * How to indicate a measure

* Plots 
* Text
    * How to set fonts [ ]
    * How to scale, align, colour text [ ]
    * How to use text to annotate things [ ]
    * Show how text is used in different languages [ ]
    * We could use examples from here 3b1b#680  [ ]
* Formulas
    * Show different use cases: integrals, derivatives, etc. [ ]
    * Show how to label specific variables in certain colours and their limitations (e.g. I remember that it was not possible to colour variables that are written in a tex vector) [ ]
    * Show how to align equations in a way that they look nicely (e.g. how to make equal signs with the same indent level) [ ]
* 3D 
* Camera settings
* Animations
    * Transformations
    * Updaters
         * normal updaters with dt [kolibril]
         * updaters with valuetrackers [kolibril]
* Neat projects
* AdvancedProjects

---> Still TODO: Add import statements to all examples.




## How to write examples
When you want to edit them/or add new examples, they can be found in `/manim-community/docs/source`.
In this folder, you can see ".rts" files (the format is restructured text, similar to markdown),  one file per example category.
In one file, e.g. `formulas.rst` you can see several manim examples. Every Example is in a separate block, and it can look like this:

  
```
Formulas
=================================

.. manim:: Formula1
    :quality: medium
    :save_last_frame:

    class Formula1(Scene):
        def construct(self):
            t = MathTex(r"\int_a^b f'(x) dx = f(b)- f(a)")
            self.add(t)
            self.wait(1)
```

In the building process of the docs, all `.rts` are scanned and `.. manim::` blocks are identified as scenes, that will be run by the current version of manim.

Here is the syntax:
* `.. manim:: Formula1` has no indentation.
* The flags are followed in the next line (no blank line here!), with the indention level of one tab.
* All flags can be added by having them lined up next to each other. Possible flags are:
    *  `:quality:` medium   
Controls render quality of the video, in analogy to the corresponding command-line flags. The default for the docs should be medium, but one can also use low or high here.
    *  `:save_last_frame:` the last frame of the scene will be rendered and displayed, instead of a video.
    *  `:hide_source:` Hides the python code and only shows the rendered example.

* After the last flag, there is an empty line
* Finally, here comes the manim code, also with start indention level of one tab, and python related indention.
* After the code block, set one blank line.

In the example above, `Formula1` followed by  `.. manim::` and is the scene that will be rendered, so in the python code the class must have the same name: `class Formula1(Scene)`


Further notes:
* Sometimes, when you reload an example in your browser, it has still the old website somewhere in its cache. If this is the case, delete the website cache, or alternatively open a new "incognito" tab" in your browser, then the lastest docs should be shown
 
