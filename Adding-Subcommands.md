# This is outdated

# General Overview

When adding a subcommand to Manim, the following files may be modified: 
- [`manim/__main__.py`](https://github.com/ManimCommunity/manim/blob/master/manim/__main__.py)
- [`manim/config/config_utils.py`](https://github.com/ManimCommunity/manim/blob/master/manim/config/config_utils.py)

`__main__.py` needs to be modified in order to change the flow of execution if your brand new subcommand is encountered.
`config_utils.py` needs to be modified since that's where you'll write the code to ensure the detection of your subcommand.


# Let's do this.

### `config/config_utils.py`

#### Initialisation Function

First off, add a function that initialises _everything_ related to your subcommand's argument parser. I'll use `_init_cfg_subcmd` as a reference:

If your subcommand has further sub-subcommands like `manim cfg write`, where `write` is a sub-subcommand, you'll need to add a subparser to the original argparse subparser.

```py

def _init_cfg_subcmd(subparsers):
    cfg_related = subparsers.add_parser("cfg")
```

If your sub-subcommand itself has multiple options, like `manim cfg write --level user`, then you'll have to account for that like I have in the code below. 

```py
    cfg_subparsers = cfg_related.add_subparsers(dest="cfg_subcommand")

    cfg_write_parser = cfg_subparsers.add_parser("write")
    cfg_write_parser.add_argument(
        "--level",
        choices=["user", "cwd"],
        default=None,
        help="Specify if this config is for user or just the working directory.",
    )

```

If not, you don't need to add a subparser like `cfg_write_parser`, and can directly `add_argument()` to `cfg_related` (your equivalent variable of it), after you assign `cfg_related = subparsers.add_parser("cfg")`, or your equivalent: 

```py
    cfg_subparsers.add_parser("show")
```

At the very end, make sure to return the subparser you created for your subcommand.

```
    cfg_export_parser = cfg_subparsers.add_parser("export")
    cfg_export_parser.add_argument("--dir", default=os.getcwd())

    return cfg_related
```

Your subcommand's argument parser can now be initialised with a simple function call now.

#### Modifying `_subcommand_name` to add your own to the list:

Just add the name of your subcommand (what the end user will have to use) in the list `NON_ANIM_UTILS`.

`NON_ANIM_UTILS = ["cfg", "--help", "-h"]`

#### Editing `_parse_cli` to do stuff when it recognises your subcommand
I'll break down line by line what has to be added/changed:

```py
def _parse_cli(arg_list, input=True):
    parser = argparse.ArgumentParser(
        description="Animation engine for explanatory math videos",
        epilog="Made with <3 by the manim community devs",
    )
```
Nothing to do here. This should remain the same, aside from naming differences.

```py
    if input:
        # If the only command is `manim`, we want both subcommands like `cfg`
        # and mandatory positional arguments like `file` to show up in the help section.
        only_manim = len(sys.argv) == 1
```
This shouldn't have to change. Your subcommand's name probably doesn't have spaces in it, and if it does, it shouldn't.

```py
        if only_manim or _subcommand_name():
            subparsers = parser.add_subparsers(dest="subcommands")
```
All this does is add a subparser to the main argparse parser. Shouldn't have to change, aside from naming differences.

```py
            # More subcommands can be added here, with elif statements.
            # If a help command is passed, we still want subcommands to show
            # up, so we check for help commands as well before adding the
            # subcommand's subparser.
            if only_manim or _subcommand_name() in ["cfg", "--help", "-h"]:
                cfg_related = _init_cfg_subcmd(subparsers)
```

And here, you'll want to add more `elif` statements, with the contents very much like the one above where you call the initialisation function you defined earlier and assign it to a meaningful variable for use later.
Keep adding as many as you need. Note that this `elif` is ONLY for the main subcommand that comes immediately after the `manim` command, like `cfg` in `manim cfg`.

Next, right before the function `_parse_cli` returns something, after it adds arguments for every single one of the main `manim` command's parameters:

```py
    parser.add_argument(
        "--progress_bar",
        type=_str2bool,
        help="Display the progress bar",
        metavar="True/False",
    )
```
This is just to let you know where you need to be in the code.

```py
    parsed = parser.parse_args(arg_list)
    if hasattr(parsed, "subcommands"):
        if _subcommand_name() == "cfg":
            setattr(
                parsed,
                "cfg_subcommand",
                cfg_related.parse_args(sys.argv[2:]).cfg_subcommand,
            )
```
Add `elif` statements after `if _subcommand_name() == "cfg":` so your subcommand can also be parsed. The code itself shouldn't change much. Just make sure your'e using the right subparsers.

The `setattr` adds a `cfg_subcommand` attribute to the `parsed` CLI arguments, and sets it to the subparser that you initialised in the line `cfg_subparsers = cfg_related.add_subparsers(dest="cfg_subcommand")` in your initialisation function.

```
    return parsed
```

Return the parsed arguments.

### Editing `__main__.py` to execute the proper functions for each subcommand:

Add the functions used by your subcommand in the imports:

```py
from .config import cfg_subcmds
```

Divert the control flow if your subcommand is found:

```py

def main():
    if hasattr(args, "subcommands"):
```

Add `elif` statements like the following for your subcommand.

```py
        if "cfg" in args.subcommands:
            if args.cfg_subcommand is not None:
                subcommand = args.cfg_subcommand
                if subcommand == "write":
                    cfg_subcmds.write(args.level, args.open)
                elif subcommand == "show":
                    cfg_subcmds.show()
                elif subcommand == "export":
                    cfg_subcmds.export(args.dir)

            else:
                logger.error("No argument provided; Exiting...")

```

# Checking

Your subcommand should be added.

Run `manim` with no arguments to see if your subcommand shows up. Also invoke the help screen with `manim -h` to see if your help strings are also visible.