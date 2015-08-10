## Folder Structure

```
/revolver -- top 'application name' level folder
	README.md
	LICENSE.md
	setup.py

	/revolver -- code of application
		__init__.py # version info, entry point?
		revolver.py
		release.py # update version, push to github, pypi, create exes
		/parser
			__init__.py
			eparser.py
			io.py
		/ui
			__init__.py
			ui.py
			autocomplete_entry.py
			config.ini
		/evolve-bjects
			__init__.py
			egame.py

	/docs
      /wiki -- submodule
      generated_docs
	/tests
```

## Semantic Versioning

Most python applications seem to have one place for version, in setup.py.

## imports

Import are possible with folders with `__init__.py` (modules).
