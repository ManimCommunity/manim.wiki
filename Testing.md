When adding a new feature, it should always be tested. Tests prevent manim from breaking at each new feature added by checking if any other feature has been broken and/or been unintentionally modified.

## Table of Contents:
- [How do tests work here?](#How-do-tests-work-here?)
  * [How it works](#How-it-works)
  * [Architecture](#Architecture)
- [Adding a new test](#Adding-a-new-test)
  * [Simple tests](#simple-tests)
  * [Graphical Unit Test](#graphical-unit-test)
  * [Videos tests](#videos-tests)

## How do tests work here?
To conduct our tests, we use `pytest`. Running the `pytest` command in `manim/` will start the testing process, and will show if there is something wrong. 

Some useful pytest flags: 
- `-x`, that will make pytest stop at the first fail, 
- `-s`, that will make pytest display all the print messages (including those during scene generation, like DEBUG messages). 
- `--skip_slow` will skip the (arbitrarly) slow tests. 
- `--show_diff` will show a visual comparison in case an unit test is failing.
### How it works: 
At the moment there are three type of tests : 
#### - Graphical unit tests. 
Essentially, because `manim` is a video library, we tests frames. To do so, we take a pre-rendered frame of each feature and compare a the last frame of the feature rendered (in the form of a numpy array). If it matches, the tests are successful. If one wants to visually see the what has changed, you can use `--show_diff` flag along with `pytest` to be able to visualize what is different. 
#### - Videos format tests.
As Manim is a video library, we have to test videos as well. Unfortunalty, we can test directly video content as manim outputs videos that can slightly differ from a system to another. Nevertheless, for some reason related to ffmpeg (the software that uses manim to generate videos) it's impossible to test video content, as the latter is system-dependent. We just compare videos configuration values, exported in a .json. Read below. 
#### - "Classical" unit tests. 
Basically test for pretty much everything. For example, there a test for `Mobject`, that checks if it can be added to a Scene, etc .. 

### Architecture:
`Tests` directory looks like this: 
```
.
├── conftest.py
├── control_data
│   ├── graphical_units_data
│   │   ├── creation
│   │   │   ├── DrawBorderThenFillTest.npy
│   │   │   ├── FadeInFromDownTest.npy
│   │   │   ├── FadeInFromLargeTest.npy
│   │   │   ├── FadeInFromTest.npy
│   │   │   ├── FadeInTest.npy
│   │   │   ├── ...
│   │   ├── geometry
│   │   │   ├── AnnularSectorTest.npy
│   │   │   ├── AnnulusTest.npy
│   │   │   ├── ArcBetweenPointsTest.npy
│   │   │   ├── ArcTest.npy
│   │   │   ├── CircleTest.npy
│   │   │   ├── CoordinatesTest.npy
│   │   │   ├── ...
│   │   ├── graph
│   │   │   ├── ...
|   |   |   | ...
│   └── videos_data
│       ├── SquareToCircleWithDefaultValues.json
│       └── SquareToCircleWithlFlag.json
├── helpers
│   ├── graphical_units.py
│   ├── __init__.py
│   └── video_utils.py
├── __init__.py
├── test_camera.py
├── test_config.py
├── test_container.py
├── test_copy.py
├── test_vectorized_mobject.py
├── test_graphical_units
│   ├── conftest.py
│   ├── __init__.py
│   ├── test_creation.py
│   ├── test_geometry.py
│   ├── test_graph.py
│   ├── test_indication.py
│   ├── test_movements.py
│   ├── test_threed.py
│   ├── test_transform.py
│   └── test_updaters.py
├── test_logging
│   ├── basic_scenes.py
│   ├── expected.txt
│   ├── testloggingconfig.cfg
│   └── test_logging.py
├── test_scene_rendering
│   ├── conftest.py
│   ├── __init__.py
│   ├── simple_scenes.py
│   ├── standard_config.cfg
│   └── test_cli_flags.py
└── utils
    ├── commands.py
    ├── GraphicalUnitTester.py
    ├── __init__.py
    ├── testing_utils.py
    └── video_tester.py
   ...
``` 
**The important directories are :**
1. `control_data/` : Here are saved, well, control data (or reference data). In `control_data/graphical_units_data/` are all the .npy (represented the last frame) used in graphical unit tests videos, and in `control_data/videos_data/` some .json used to check videos.
2. `test_graphical_units/` is self explantory
2. `test_scene_rendering/` contains every test that needs to render a scene in a way or another. For example, CLI flags (end-to-end tests) are there. 
2. `utils/` contains useful functions used by pytest to test. Note : the fixtures are not contained here, they are all in the different `conftest.py`. 
2. `helpers/` is probably what you will use the most. It contains helpers for dev to set up new graphical or video tests. We will come to this in a bit.


## Adding a new test

Before we start, it's better if you have some `pytest` knowledge. 
There are only a few steps to take, but you must **very closely** follow the syntax and the structure presented.

### Simple tests:
Pytest determines which functions are tests by searching for files whose names begin with "test_" and then within those files for functions beginning with "test" or classes beginning with "Test".
These kind of tests must be in `tests/` You can see plenty of example, like `tests/test_container.py`

### Graphical Unit Test:
First of all, the test must be written in the correct file. Follow the structure presented above: the filename must be something like test_<module_name>.py.

For example, let's say that I want to test `Circle` object. Circle lives within `geometry.py`, so my filename will be `test_geometry.py`.

Then, write the tested Scene in `test_geometry.py`:
```python
class CircleTest(Scene):
    def construct(self):
        circle = Circle()
        self.play(Animation(circle))
```
Scene names must follow a precise syntax. Its name **must** be `<thing_tested>Test`. The construct must be restricted to the strict related to the object tested, as we only want to test a precise thing. For example, here, I just put Animation to show the circle as my aim is to test `Circle` and not any animation. 

Note : if there is already the test_<module_name>.py, you don't need to do the following.
Scene will be tested thanks to `GraphicalUnitTester` that lives in `tests/utils/GraphicalUnitTester.py` 
To import it, we simply do `from ..utils.GraphicalUnitTester import GraphicalUnitTester`.

To test all the scenes in the module, we do the following : 
```python
@pytest.mark.parametrize("scene_to_test", get_scenes_to_test(__name__), indirect=False)
def test_scene(scene_to_test, tmpdir, show_diff):
    GraphicalUnitTester(scene_to_test[1], MODULE_NAME, tmpdir).test(show_diff=show_diff)
```

The first line is a pytest thing. [Read the documentation of that ](https://docs.pytest.org/en/stable/parametrize.html) if you are not confortable with this notion. It is basically used to run a test function several times, with different parameters. Here, we put as parameters all the scenes in the file a row. 

_Note : The parameters are pytest fixtures. It's basically parameters that pytest will fill up when running. Here, tmpdir is a temporary directory, show_diff is the flag --show_diff. (scene_to_test result of the `pytest.parametrize`)_

Now, if you run pytest, you should have an assertion error `File Not Found` It's because you haven't created control data for your test. 
To create some, it's very simple. You basically want to use `helpers.graphical_units.set_test_scene`

Next, we want to create our control data for our `CircleTest`
There is a file called tests/template_generate_graphical_units_data.py that you can use for this purpose. 

It will looks like this : 
```python
class CircleTest(Scene):
    def construct(self):
        circle = Circle()
        self.play(Animation(circle))

set_test_scene(CircleTest, "geometry") 
```
`set_test_scene` takes two parameters : the scene to test, and the module name. It will automatically generate the control data at the right place (in this case, in `tests/control_data/graphical_units_data/geometry/CircleTest.npy` ). That's all. 
Please make sure that you add the control data to git as soon as it is produced.
Further, make sure that you don't include changes to the template script to your pull request so that the template file (template_generate_graphical_units_data.py) will be still available for others.
### Videos tests:

To test videos generated, we use the decorator `tests.utils.videos_tester.video_comparison`
Example of usage : 
```python
@video_comparison(
    "SquareToCircleWithlFlag.json", "videos/simple_scenes/480p15/SquareToCircle.mp4"
)
def test_basic_scene_l_flag(tmp_path, manim_cfg_file, simple_scenes_path):
    scene_name = "SquareToCircle"
    command = [
        "python",
        "-m",
        "manim",
        simple_scenes_path,
        scene_name,
        "-l",
        "--media_dir",
        str(tmp_path),
    ]
    out, err, exit_code = capture(command)
    assert exit_code == 0, err
```
_Note : assert exit_code == 0, err stands in case of the command fails to run._
The decorator takes two arguments : json name and the path where the video should be generated, starting from the `medias/` dir.
Note the fixtures here 
- tmp_path is a pytest fixture to get a tmp_path. Manim will output here, according to the flag `--media_dir`.
- `manim_cfg_file` fixture that return a path pointing to `test_scene_rendering/standard_config.cfg`. It's just to shorten the code, in the case multiple tests need to use this cfg file. 
- `simple_scenes_path` same as above, except for `test_scene_rendering/simple_scene.py`

You have to generate a .json first to be able to test your video. To do that, use `helpers.save_control_data_from_video`.
Example, for a test that will check if the l flag works properly.
We first render a video using the -l flag and from the scene we will test (in our case, it will be SquareToCircle, that lives in `test_scene_rendering/simple_scene.py`. 
Place yourself in tests/, create a file (let's say, create_data.py (that you will remove as soon as you're done)). Then we just do : 
```python 
save_control_data_from_video(<path-to-video>, "SquareToCircleWithlFlag.json"). 
```
Running this will save `control_data/videos_data/SquareToCircleWithlFlag.json`, whoch will looks like this : 
```json
{
    "name": "SquareToCircleWithlFlag",
    "config": {
        "codec_name": "h264",
        "width": 854,
        "height": 480,
        "avg_frame_rate": "15/1",
        "duration": "1.000000",
        "nb_frames": "15"
    }
}
```



If you have any question don't hesitate to either open an issue, ask on discord or directly in your Pull Request.