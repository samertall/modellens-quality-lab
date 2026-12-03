# Contributing to ModelLens AI

Use an issue to discuss significant changes before opening a pull request. Describe motivation, affected behavior, tests and known limitations. Preserve upstream copyright and AGPL-3.0-or-later notices. Submit only code you have rights to contribute.

Run `python -m unittest discover -s tests -p 'test_modellens*.py' -v` from the root for the independent toolkit. Install with `python -m pip install -e .` before testing. Run `python -m ruff check .` with Ruff installed. Include regression tests for bugs and update docs for public behavior changes. Never commit secrets, private datasets or model weights. Be respectful and report security issues privately through the process in SECURITY.md.
