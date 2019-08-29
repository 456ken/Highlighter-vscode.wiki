Welcome to the Highlighter-vscode wiki!

# Memo

[Simple Example to implement VS Code TreeDataProvider with JSON data - Stackoverflow](https://stackoverflow.com/questions/56534723/simple-example-to-implement-vs-code-treedataprovider-with-json-data)

[Documentation Typescript](https://www.typescriptlang.org/docs/home.html)

[Javascript Reference](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference)

[Usage Node.js](https://nodejs.org/docs/latest-v8.x/api/synopsis.html)

[ICONSVG](https://iconsvg.xyz/)

# Code

``` json
{
    "name": "multicolorhighlighter",
    "displayName": "multicolorhighlighter",
    "description": "",
    "version": "0.0.1",
    "publisher": "456ken",
    "engines": {
        "vscode": "^1.36.0"
    },
    "categories": [
        "Other"
    ],
    "activationEvents": [
        "*"
    ],
    "main": "./out/src/extension",
    "contributes": {
        "commands": [
            {
                "command": "keywordlist.add",
                "title": "Add Keyword"
            },
            {
                "command": "keywordlist.delete",
                "title": "Delete Keyword"
            },
            {
                "command": "highlighter.add",
                "title": "Add highlighter color"
            },
            {
                "command": "highlighter.delete",
                "title": "Delete highlighter color"
            }
        ],
        "viewsContainers": {
            "activitybar": [
                {
                    "id": "multicolorhighlighter",
                    "title": "Multi Color Highlighter",
                    "icon": "media/mch.svg"
                }
            ]
        },
        "views": {
            "multicolorhighlighter": [
                {
                    "id": "keywordlist",
                    "name": "Keyword List"
                }
            ]
        },
        "menus": {
            "view/item/context": [
                {
                    "command": "keywordlist.add",
                    "when": "view == keywordlist && viewItem == highlighter",
                    "group": "inline"
                },
                {
                    "command": "keywordlist.delete",
                    "when": "view == keywordlist && viewItem == keyworditem",
                    "group": "inline"
                },
                {
                    "command": "highlighter.delete",
                    "when": "view == keywordlist && viewItem == highlighter",
                    "group": "inline"
                }
            ],
            "view/title": [
                {
                    "command": "highlighter.add",
                    "when": "view == keywordlist",
                    "group": "navigation"
                }
            ]
        }
    },
    "scripts": {
        "vscode:prepublish": "npm run compile",
        "compile": "tsc -p ./",
        "watch": "tsc -watch -p ./",
        "postinstall": "node ./node_modules/vscode/bin/install",
        "test": "npm run compile && node ./node_modules/vscode/bin/test"
    },
    "devDependencies": {
        "typescript": "^2.6.1",
        "vscode": "^1.1.21",
        "tslint": "^5.8.0",
        "@types/node": "^8.10.25",
        "@types/mocha": "^2.2.42"
    }
}
```
``` svg
<svg xmlns="http://www.w3.org/2000/svg" width="60" height="60" fill="#ffff00" stroke="#ffff00" stroke-linecap="square" stroke-linejoin="arcs" stroke-width="3" viewBox="0 0 24 24">
    <rect width="18" height="18" x="3" y="3" rx="2" ry="2"/>
</svg>
```
``` typescript
'use strict';
// The module 'vscode' contains the VS Code extensibility API
// Import the module and reference it with the alias vscode in your code below
import * as vscode from 'vscode';
import { MCHTreeDataProvider } from './MCHTree';

// this method is called when your extension is activated
// your extension is activated the very first time the command is executed
export function activate(context: vscode.ExtensionContext) {

    const MCHTreeDataProviderInstance = new MCHTreeDataProvider(context);
    let disposable = vscode.window.registerTreeDataProvider('keywordlist', MCHTreeDataProviderInstance);
    context.subscriptions.push(disposable);

    disposable = vscode.commands.registerCommand('highlighter.add', () => MCHTreeDataProviderInstance.add());
    context.subscriptions.push(disposable);
    disposable = vscode.commands.registerCommand('highlighter.delete', offset => MCHTreeDataProviderInstance.delete(offset));
    context.subscriptions.push(disposable);
    disposable = vscode.commands.registerCommand('keywordlist.add', offset => MCHTreeDataProviderInstance.add(offset));
    context.subscriptions.push(disposable);
    disposable = vscode.commands.registerCommand('keywordlist.delete', offset => MCHTreeDataProviderInstance.delete(offset));
    context.subscriptions.push(disposable);
    disposable = vscode.window.onDidChangeVisibleTextEditors(editors => MCHTreeDataProviderInstance.refresh(editors));
    context.subscriptions.push(disposable);
}

// this method is called when your extension is deactivated
export function deactivate() {
}
```

``` typescript
import * as vscode from 'vscode';

type ColorInfo = {
	name: string,
	code: string,
	icon: string
};

export class MCHTreeDataProvider implements vscode.TreeDataProvider<vscode.TreeItem> {
	_onDidChangeTreeData: vscode.EventEmitter<vscode.TreeItem | null> = new vscode.EventEmitter<vscode.TreeItem | null>();
	onDidChangeTreeData: vscode.Event<vscode.TreeItem | null> = this._onDidChangeTreeData.event;

	data: Highlighter[] = [];

	_colorset: ColorInfo[] = [
		{ name: 'red', code: '#FF0000', icon: this.context.asAbsolutePath('resources/red.svg') },
		{ name: 'green', code: '#00FF00', icon: this.context.asAbsolutePath('resources/green.svg') },
		{ name: 'blue', code: '#0000FF', icon: this.context.asAbsolutePath('resources/blue.svg') },
		{ name: 'yellow', code: '#FFFF00', icon: this.context.asAbsolutePath('resources/yellow.svg') },
		{ name: 'pink', code: '#FF00FF', icon: this.context.asAbsolutePath('resources/pink.svg') },
		{ name: 'cyan', code: '#00FFFF', icon: this.context.asAbsolutePath('resources/cyan.svg') },
	];
	ColorSet = {
		Red: this._colorset[0],
		Green: this._colorset[1],
		Blue: this._colorset[2],
		Yellow: this._colorset[3],
		Pink: this._colorset[4],
		Cyan: this._colorset[5],
	};

	delete(offset: vscode.TreeItem) {
		console.log(`Get value ${offset.label}.`);

		if (offset instanceof Highlighter) {
			offset.delete();

			this.data = this.data.filter(highlighter => highlighter !== offset);
			this.refresh();
		}
		else if (offset instanceof KeywordItem) {
			this.data.forEach(highlighter => {
				highlighter.keywordItems = highlighter.keywordItems.filter(keyworditem => keyworditem !== offset);
			});
			this.refresh();
		}
	}

	add(offset?: vscode.TreeItem) {
		if (!offset) {
			// Add the color of the highlighter
			vscode.window.showQuickPick(this._colorset.map(item => item.name)).then(select => {
				if (select !== undefined) {
					var colorinfo = this._colorset.filter(value => value.name === select)[0];
					if (this.data.findIndex(highlighter => highlighter.colortype === colorinfo) < 0) {
						this.data.push(new Highlighter(colorinfo, []));
						this.refresh();
					}
				}
			});
		}
		else if (offset instanceof Highlighter) {
			// Add a keyword.
			vscode.window.showInputBox({ placeHolder: "Input keyword." }).then(keyword => {
				if (keyword !== undefined) {
					offset.add(keyword);
					offset.refresh();
					this.refresh();
				}
			});
		}
	}

	refresh(editors?: vscode.TextEditor[]) {
		this._onDidChangeTreeData.fire();
		this.data.forEach(highlighter => highlighter.refresh(editors));
	}

	constructor(private context: vscode.ExtensionContext) {
		this.data = [
			new Highlighter(this.ColorSet.Green, [])
		];
	}
	getTreeItem(element: KeywordItem | Highlighter): vscode.TreeItem | Thenable<vscode.TreeItem> {
		return element;
	}
	getChildren(element?: KeywordItem | Highlighter | undefined): vscode.ProviderResult<vscode.TreeItem[]> {
		if (!element) {
			return this.data;
		}
		else if (element instanceof Highlighter) {
			return element.keywordItems;
		}
		else {
			return [];
		}
	}
}

class Highlighter extends vscode.TreeItem {
	decorator: vscode.TextEditorDecorationType | undefined;
	colortype: ColorInfo;
	private children: KeywordItem[];

	constructor(colortype: ColorInfo, children: KeywordItem[]) {
		super(colortype.name, vscode.TreeItemCollapsibleState.Expanded);
		this.colortype = colortype;
		this.children = children;
		this.iconPath = colortype.icon;
	}

	get keywordItems() {
		return this.children;
	}
	set keywordItems(children: KeywordItem[]) {
		this.children = children;
		this.refresh();
	}

	add(keyword: string | KeywordItem) {
		if (keyword instanceof KeywordItem) {
			keyword.parent = this;
		}
		else {
			this.children.push(new KeywordItem(keyword, this));
		}
	}

	delete() {
		if (this.decorator !== undefined) {
			this.decorator.dispose();
		}
	}

	refresh(editors?: vscode.TextEditor[]) {
		//console.log(`Call refresh ${this.colortype.name} color!`);
		if (this.decorator !== undefined) {
			this.decorator.dispose();
		}

		this.decorator = vscode.window.createTextEditorDecorationType({
			overviewRulerColor: this.colortype.code,
			overviewRulerLane: vscode.OverviewRulerLane.Center,
			light: {
				backgroundColor: this.colortype.code + '55'
			},
			dark: {
				backgroundColor: this.colortype.code + 'AA'
			}
		});

		if (editors === undefined) {
			editors = vscode.window.visibleTextEditors;
		}

		editors.forEach(editor => {
			if (editor === undefined) {
				return;
			}
			const text = editor.document.getText();
			const targets: vscode.DecorationOptions[] = [];
			let match;
			this.children.forEach(keyworditem => {
				const regEx = new RegExp(keyworditem.label, 'g');
				while (match = regEx.exec(text)) {
					const startPos = editor.document.positionAt(match.index);
					const endPos = editor.document.positionAt(match.index + match[0].length);
					targets.push({ range: new vscode.Range(startPos, endPos) });
				}
			});

			if (this.decorator !== undefined && 0 < targets.length) {
				editor.setDecorations(this.decorator, targets);
			}
		});
	}

	contextValue = "highlighter";
}

class KeywordItem extends vscode.TreeItem {
	parent: Highlighter|undefined;

	constructor(public label: string, parent?:Highlighter) {
		super(label, vscode.TreeItemCollapsibleState.None);
		this.parent = parent;
	}

	contextValue = "keyworditem";
}
```
