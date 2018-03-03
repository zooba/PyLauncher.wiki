Welcome to the PyLauncher wiki!

This tool doesn't exist yet, so this page describes hypothetically how it would work. It focuses on Windows because that what I'm focusing on, but should be largely portable with modifications to file names and substitutes for the [PEP 514](https://www.python.org/dev/peps/pep-0514/) stuff.

Overview
===

The launcher would be installed in a global location named `python.exe` that is on `PATH`. It would also be hard-linked as other specific names such as `python3.exe`, `python3.6.exe` and `pip3.6.exe`. Users can then start the launcher from anywhere on their system.

On start, the launcher determines the install of Python to use based on either its own filename, the first command-line argument, the shebang line of the startup script, user configuration, or "any". At this point, the actual available installs of Python have not been queried, but we have developed a search query based on the distribution, version, and potentially whether interpreters on `PATH` should be considered.

Once the query has been created, all matching installs are enumerated. The highest version will be launched as a child process, and the launcher will remain running as long as the child does.

Where the filename of the launcher does not start with `python`, it is assumed to be an executable module name that can be run with `-m <module>`. This allows the launcher to be renamed `pip.exe` to allow the same logic (except for shebang lines) for selecting a version of `pip`.

Selecting a Python install
===

On start, the launcher determines the [company](https://www.python.org/dev/peps/pep-0514/#company) and [tag](https://www.python.org/dev/peps/pep-0514/#tag) for the preferred installation of Python. The following items are checked, and is short-circuited at the first success.

Launcher filename
---
Get the current module name and run it through this regex:

```
(?<module>.+?)(?<tag>\d|\d\.\d+)\.exe
```

For example, `python3.exe`, `pip3.6.exe`, `rst2html.exe` all match. Only numeric tags are supported, and they are required for this match - the default behaviour handles the case where no tag is specified.

Note that names like `rst2html4.exe` are ambiguous and will match as a single digit version number (4). Since we have no reliable way to resolve modules, this is unavoidable. Don't use the launcher for names like this.

Command line arguments
---
Get `argv[1]` and if it starts with `[-/]\d` or else has no prefix but is not a file, keep it. It will be interpreted first as a tag prefix, and secondly as a company-tag pair separated with a hyphen, with special fallback handling for the `-32` suffix (described later, as it is common to other methods).

For example, `-3`, `/3.6-32`, `continuumanalytics-anaconda36-510`, `anaconda36-510`.

When resolving, if this argument is successfully used to find an installation it will not be passed to the process. However, if this argument fails to resolve, it will be passed to whichever executable is eventually selected.

Shebang line
---
If `argv[1]` is a file, open it and read the first line (UTF-8 by default, UTF-16 if there's a BOM). Trim the marker and match it to one of these regexes:

```
/usr(/local)?/bin(?<env>/env )?(?<module>\w+?)(?<tag>\d|\d\.\d+)?
(?<path>"?(\w\:|\.+).+)
python (?<argv1>([-/]\d|\w).+)(\s+-m\s+(?<module>\w+?))?
(?<module>\w+?)(?<tag>\d|\d\.\d+)?$
```

If a path is matched, no further search will be conducted and the launcher will simply launch the specified executable with the existing `argv` appended.

If `env` is matched, an extra search of `PATH` will be conducted later.

If `argv1` is matched, it is interpreted as if it were passed as a command line argument above. (The launcher will be careful never to relaunch itself.) This is the only way to specify a company in the shebang line.

Otherwise, `module` and `tag` are retained for the search later.

User configuration
---

If nothing has been found yet, the launcher will try to open its own filename with the extension changed to `.ini`. If the file is not found, it will attempt to read `python.ini` from its directory. If the file contains a section matching the launcher's filename, that section is read. Otherwise, `default` is read.

```ini
[default]
Company=PythonCore
Tag=3.6
Env=true

[pip3.6]
Company=PythonCore
Tag=3.6
Module=pip

[conda]
Company=ContinuumAnalytics
Tag=Anaconda36-510
Module=conda

[ipy]
Path=C:\Program Files\IronPython\ipy.exe
```

Last chance
---
If no search restrictions have been found by this point, search will do an environment search and consider all available installs.

Install Resolution
===

Path
---
If a path has been specified, either in a shebang line or configuration file, no resolution takes place. The path is used as-is.

Environment
---
If an environment search has been enabled, each directory in `PATH` except for the one containing the launcher is searched for another executable with the same filename as the launcher.

Tag/Company
---
If a Tag and/or Company have been specified, they are looked up in the registry. If specified, the Company value must be an unambiguous prefix match for exactly one registered install, and the tag search is then restricted to this Company. The Tag can be a prefix match for one or more installs. Installs are sorted by Tag (reverse alphanumerically) and the first `PythonCore` match is selected, or else the first other match.

If no match is found and the Tag ends with `-32`, the suffix is removed and the search repeated, but only installs with `SysArchitecture == '32bit'` will be considered.

If a match is found and Module has been specified, `-m <module>` is prepended to the arguments.

Argv1
---
If Argv1 has been specified, any leading `-` or `/` will be removed and the remaining text is treated as a Tag for the search as described above.

If no matches are found, the text is partitioned at each hyphen and the parts treated as Company and Tag for the search. That is, `A-B-C` will be tried as `Company, Tag = "", "A-B-C"` first, then `"A", "B-C"`, then `"A-B", "C"`, and finally `"A-B-C", ""`.

If a match is found, the argument is removed from the command line and will not be passed to the created process. If a Module has been specified, `-m <module>` is prepended to the arguments.

Last chance
---
If no match has been found, all entries in the registry are considered. Installs are sorted by Tag (reverse alphanumerically) and the first `PythonCore` match is selected, or else the first other match.