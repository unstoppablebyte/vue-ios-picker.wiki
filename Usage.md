## Install

npm
```shell
npm i -S vue3-ios-picker
```

## Usage

```javascript
// import and use
import 'vue3-ios-picker/dist/ios-picker.css';
import IosPicker from 'vue-ios-picker';

import YourComponent from './YourComponent.vue';

const app = createApp(YourComponent);
app.use(IosPicker);
...
// in your template
<ios-picker ref="ios-picker" :configuration="data" @update="onUpdateData(selectedGroupIndex, selectedListIndex, selectedValue)" />
```

## props

| name                       | type       |  default      | explain                          |
| :------------------------- | :--------- | :------------ | :------------------------------- |
| `data`                     | `Array`    | []            | SmoothPicker initial data        |
| `data[i].currentIndex`     | `Number`   | 0             | Current index of this group's list |
| `data[i].flex`             | `Number`   | 1             | Group weights in parent width `1..12` |
| `data[i].list`             | `Array`    | -             | List of the group                |
| `data[i].list[j]`          | `String` or `Object` | -   | Item in the list of group, use `value` key when it is a object item |
| `data[i].onClick`          | `Function` | -             | Click event on the middle layer of this group, pass two arguments, this group index `gIndex` and selected index `iIndex` of this group |
| `data[i].textAlign`        | `String`   | -             | `left` `center` or `right` in item block |
| `data[i].className`        | `String`   | -             | Your custom class name for this group |
| `data[i].divider`          | `Boolean`  | false         | If it is true, then `onClick` `list` `currentIndex` will be not used |
| `data[i].text`             | `String`   | -             | Just used when `divider` is true |

## events
| name                 | arguments   | explain                         |
| :------------------- | :---------- | :------------------------------ |
| update               | selectedGroupIndex | the index from selected group |
|                      | selectedItemIndex  | the selected item index from group list |
|                      | selectedValue      | the selected item value |

## Examples

comming soon