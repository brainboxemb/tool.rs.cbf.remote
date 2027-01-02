# Changelog

What you notice when you use CBF Editor. What is merged after the last release is under *Unreleased*. Each
version says which CBF is inside; the
[changelog of CBF](https://github.com/brainboxemb/lib.py.cad.cbf/blob/main/CHANGELOG.md) tells what is new in that.

## Unreleased

## 0.2.3 - 2027-01-02

With CBF 0.4.0 inside.

- The explorer also shows a model that is made in a block, as `with Component("Table") as model:`. It left
  those out.

## 0.2.2 - 2026-12-31

With CBF 0.3.0.dev6 (36eb2e3) inside.

- The explorer also shows a model that does not import `cbf` itself, such as a variant with only
  `from edge_coupler import EdgeCoupler`. It left those out.

## 0.2.1 - 2026-12-31

With CBF 0.3.0.dev6 (36eb2e3) inside.

## 0.2.0 - 2026-12-30

With CBF 0.3.0.dev4 (ce65d55) inside.

- A model can use the newest of CBF, such as `cbf.helpers`, a `Parameter` in a class, and a number of copies
  that follows a parameter. The editor of 0.1.1 said *No module named 'cbf.helpers'*.
- *Project files*, below the explorer, shows which files a model uses, and which files those use. It is there
  as soon as you open the model, without a run.
- `proj.yml` is a button behind its model in the explorer, and no longer a line below it.

## 0.1.1 - 2026-12-30

With CBF 0.2.0 inside.

- The download is a zip with the program, of 21 MB in place of 50 MB.

## 0.1.0 - 2026-12-30

With CBF 0.2.0 inside.

The first release. The builds before it had numbers up to 0.9.1, and are older.

- Write CBF models, and build them in the SolidCraft or MitCAD that you have open. A mistake shows its line.
- Have 5 folders open, and use models from another folder with `proj.yml`.
- See every command that went to the CAD program, with its answer.
- Let an AI assistant work in the same window, through MCP.
- See which version of CBF is inside, in the title of the window and in the settings.
