When adding a new feature, it should always be tested. Tests prevent manim from breaking at each new feature added by checking if any other feature has been broken and/or been unintentionally modified.

## Table of Contents:
- [How do tests work here?](#How-do-tests-work-here?)
  * [How it works](#How-it-works)
  * [Architecture](#Architecture)
- [Adding a new test](#Adding-a-new-test)
  * [For a graphic feature](#If-this-is-a-graphic-feature-(i.e-something-that-can-be-seen-on-a-frame,-not-a-CLI-thing-etc):)
  * [For other features](#If-this-is-not-a-graphic-feature)

## How do tests work here?
To conduct our tests, we use `pytest`. Running the `pytest` command in `manim/` will start the testing process, and will show if there is something wrong. 
### How it works: 
Essentially, because `manim` is a video library, these tests focus mainly on testing frames. To do so, we take a pre-rendered frame of each feature and compare a new frame of this precise feature with it. If it matches, the tests are successful.
#### Architecture:
`Tests` directory looks like this: 
```
tests/
   tests_cache/  # (1)
      graph/
         ...
      writing/
      ...
   tests_data/  # (2)
      creation/
      geometry/
      <module_name>/
      ...
   conftest.py  # (3)
   testing_utils  # (4)
   test_CLI.py  # (5)
   test_creation.py
   test_<module_name>.py
   ...
``` 
1. `tests_cache/` is where the cache of some tests are contained. You may know that Manim sometimes caches some data (e.g, Latex data, etc) to be reused later in order to save time. Some tests use cached data as well, and it is saved here. The name of the directory corresponds to the name of the module tested. 

2. `test_data/` is the core of the tests. This is where the pre-rendered frame are stored (in the form of `numpy` array; `.npy`). To conduct our tests, we compare the rendered frame with these frames. 

3. Used by pytest, and contains some utilities for tests.

4. Contains functions that will be used to conduct our tests. The most important things here are the class `SceneTester` and `set_test_scene`. SceneTester will handle the testing process, including loading frames and comparing them. (Note: SceneTester is only used for graphic features). `set_test_scene` is used when adding a new test.

5. Here are the test files. They must begin with "test_" to be read by pytest. The syntax is the following: `test_<module_name>.py`.

## Adding a new test
There are only a few steps to take, but you must **very closely** follow the syntax and the structure presented.

### Graphic Features (i.e something that can be seen on a frame, not a CLI thing etc)
First of all, the test must be written in the correct file. Follow the structure presented above: the filename must be something like test_<module_name>.py. 

For example, let's say that I want to test `Circle` object. Circle lives within `geometry.py`, so my filename will be `test_geometry.py`.

Then, write the tested Scene:
```python
class CircleTest(Scene):
    def construct(self):
        circle = Circle()
        self.play(Animation(circle))
```

###### Below is WIP

Scene names must follow a precise syntax. Its name **must** be `<thing_tested>Test`. The construct must be restricted to the strict related to the object tested, as we only want to test a precise thing. For example, here, I just put Animation to show the circle as my aim is to test `Circle` and not any animation. 

As you may have noticed, the scenes will be tested thanks to `test_scene` function at the end of each test_<module_name>.py (expect for non-graphic feature test files). 
It looks like this: 
```python
def test_scenes(get_config_test):
    utils_test_scenes(get_scenes_to_test(__name__), get_config_test, "<module_name>")
```
Note that test_scenes began by test_ so pytest read it. `utils_test_scenes`, that live in testing_utils.py, will handle all the testing process. These lines must be within the file, otherwise no test will be run. 

Finally, you have to set up a pre-rendered frame for the feature that you just added/modified. For this, you have to use `set_test_scene` function (in `testings_utils.py`). This function will render the SceneTest and will save a `.npy` in `tests_data/<module_name>/<SceneTest_name>.npy`. 
Example of usage, for `Circle`: 
```python
from testing_utils import set_test_scene
class CircleTest(Scene):
    def construct(self):
        circle = Circle()
        self.play(Animation(circle))

set_test_scene(CircleTest, "geometry") #This will create tests_data/geometry/CircleTest.npy
```
### If this is not a graphic feature 
Write a test normally with pytest, but still in the correct file. If you're new to testing, pytest or both, I would suggest looking at pytest documentation and/or `test_CLI.py`.

If you have any question don't hesitate to either open an issue, ask on discord or directly in your Pull Request.