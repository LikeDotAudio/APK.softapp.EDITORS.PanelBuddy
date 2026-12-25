# Development ideas — EDITORS.PanelBuddy

← [Wiki home](../README.md)

Design directions that the code, comments and history show. This page is not a plan. Roadmap items live only in the root `roadmap.htm`.

## One panel, two pages

PanelBuddy and PatchPanel share `js/shared/` as a tested byte copy. The reason: a softapp has no build step and no cross-repository import.

## Drawing and model in one file

ROAD-3598 put the IFC inside the DXF on a hidden layer. A fabrication drawing then still knows what each object is.
