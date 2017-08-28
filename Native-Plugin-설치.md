1. Camera: config.xml, package.json updated by below command 
  - ionic cordova plugin add cordova-camera
  - ionic cordova plugin add cordova-plugin-file
  - ionic cordova plugin add cordova-plugin-file-transfer
  - ionic cordova plugin add cordova-plugin-filepath
2. package.json updated by below command 
  - npm install --save @ionic-native/camera
  - npm install --save @ionic-native/file
  - npm install --save @ionic-native/file-trnasfer
  - npm install --save @ionic-native/file-path
3. app.module.ts 수정
  - import { Camera } from '@ionic-native/camera';
  - import { File } from '@ionic-native/file';
  - import { FileTransfer } from '@ionic-native/file-transfer';
  - import { FilePath } from '@ionic-native/file-path';
 