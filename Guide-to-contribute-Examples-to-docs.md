Everybody is very welcome to contribute examples to the docs, which will occur here: https://manimce.readthedocs.io/en/latest/examples.html
## How examples should look like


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
    *  `:save_last_frame:` Last frame of the scene will be rendered and displayed, instead of a video.
    *  `:hide_source:` Hides the python code and only shows the rendered example.

* After the last flag, there is an empty line
* Finally, here comes the manim code, also with start indention level of one tab, and python related indention.
* After the code block, set one blank line.

In the example above, `Formula1` followed by  `.. manim::` and is the scene that will be rendered, so in the python code the class must have the same name : `class Formula1(Scene)`

