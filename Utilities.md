A set of utility functions are provided at [notebookUtils.ts](https://github.com/OneNoteDev/OneNoteApi/blob/master/src/scripts/notebookUtils.ts) to allow the application developer to traverse notebooks.

These utilities are a WIP, and more will be added in the future.

## Checking if a section exists in a list of notebooks

```javascript
OneNoteApi.NotebookUtils.sectionExistsInNotebooks(notebooks /* Notebook[] */, sectionId /* string */); // true/false
```

## Checking if a section exists in a given notebook or section group

```javascript
OneNoteApi.NotebookUtils.sectionExistsInParent(parent /* Notebook | SectionGroup */, sectionId /* string */); // true/false
```

## Determining the path from a list of notebooks to a specified section

```javascript
// Returns section path (e.g., [Notebook, SectionGroup, ..., Section]
OneNoteApi.NotebookUtils.getPathFromNotebooksToSection(notebooks /* Notebook[] */, function(section) {
    return section.name === "The section I want";
});
```

## Determining the path from the given notebook or section group to a specified section

```javascript
OneNoteApi.NotebookUtils.getPathFromParentToSection(parent /* Notebook | SectionGroup */, function(section) {
    return section.name === "The section I want"
});
```

## Getting the maximum depth of a list of notebooks

```javascript
OneNoteApi.NotebookUtils.getDepthOfNotebooks(notebooks /* Notebook[] */); // Number
```

## Getting the maximum depth of a given notebook or section group

```javascript
OneNoteApi.NotebookUtils.getDepthOfParent(parent /* Notebook | SectionGroup */); // Number
```