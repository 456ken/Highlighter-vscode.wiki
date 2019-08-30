Welcome to the Highlighter-vscode wiki!

# Memo

[Simple Example to implement VS Code TreeDataProvider with JSON data - Stackoverflow](https://stackoverflow.com/questions/56534723/simple-example-to-implement-vs-code-treedataprovider-with-json-data)

[Documentation Typescript](https://www.typescriptlang.org/docs/home.html)

[Javascript Reference](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference)

[Usage Node.js](https://nodejs.org/docs/latest-v8.x/api/synopsis.html)

[ICONSVG](https://iconsvg.xyz/)

---

var text = "aaa bbb ccc ddd aaaa bbbb cccc."
var label = "aaa";
var regex3 = new RegExp('\\b\\S*' + label + '\\S*\\b', 'g');
var match;
while (match = regex3.exec(text)) {
  console.log(match.index + ":" + match[0]);
}