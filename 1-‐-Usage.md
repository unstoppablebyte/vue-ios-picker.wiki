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
| `configuration`            | `Array`    | []            | IosPicker initial data configuration array of objects |

## configuration
```
[
    {
        currentIndex: 0, // Current index of current group's list
        flex: 1, // Group weights in parent width 1..12
    }
]
```

## events
| name                 | arguments   | explain                         |
| :------------------- | :---------- | :------------------------------ |
| update               | selectedGroupIndex | the index from selected group |
|                      | selectedItemIndex  | the selected item index from group list |
|                      | selectedValue      | the selected item value |
