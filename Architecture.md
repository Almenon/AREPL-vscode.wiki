Architecture Diagram:

Extension.ts registers the extension commands.

PreviewManager.ts creates the arepl "preview" (sidebar), starts AREPL, and registers handlers for user input.

User input goes through toAreplLogic to the arepl backend node module and gets evaluated by the python process there.

Return output goes through previewContainer and html is rendered in pythonPreview.ts

![](https://github.com/Almenon/AREPL-vscode/blob/master/dependencygraph.svg)