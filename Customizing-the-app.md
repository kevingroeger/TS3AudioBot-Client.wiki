`This guide is slightly outdated and will be updated soon!`

The app is easily customizable. If you want to provide a version to your friends without them needing to change the configuration by themselves, you can absolutely do so. 

You can also learn about how to change the standard configuration for radiostreams, adding different color schemes and more!

### How to start

Altough it can be done without, some javascript knowledge is helpful when trying to create a custom version.
Changing the standard configuration is quite easy. Make sure you have [yarn](https://yarnpkg.com/) installed on your system. 

Just clone the git repository and use `yarn` to install the required node modules.

### Standard Configuration

If you want to provide a custom version with a complete configuration to somebody, just enter the values into `/public/config.js`

Eg, you can edit your custom config like this:
```$xslt
// eslint-disable-next-line no-unused-vars
var Configs = {
  baseUrl: 'http://example.com:58913',
  savedBackground: '#000',
  botArray: [
    {
      name: 'RealCoolBot1',
      id: 0
    },{
      name: 'RealCoolBot2',
      id: 1
    }
  ],
  apiKey: ''
}

```

### Radio Configuration 

To change the radio config you can edit the file `/src/utils/radio.js`

Just add another object to the array, eg:

```javascript
[ /*...*/
  {
    src: nrj,
    name: 'NRJ',
    url: 'https://scdn.nrjaudio.fm/de/33003/mp3_128.mp3?origine=wlan&cdn_path=adswizz_lbs10&adws_out_b1'
  },{
    src: image, // either 'https://<imageurl>.<png/jpg> or imageName (see below)
    name: '<Radio Name>',
    url: 'https://<someUrl>.mp3'
  }
]
```

You can either place an Image in the images folder and import it like this:
```javascript
import imageName from '../images/imageName.<jpg/png>'
```

Or you can just provide a url to an image and input it like this:
```javascript
{
    src: 'https://<someUrl><.jpg/.png>',
    name: '<Radio Name>',
    url: 'https://<someUrl>.mp3'
  }
```

The stream url must use the format mp3 or it might not work.

### Colors

You can also add or edit the styles by changing `/src/utils/colors.js`

Knowledge in css is not required but it can help to make your own style. Just add or edit the options by providing a valid css value for 'background'.

ie.:
```
'#000'
'#e8d9f0'
'steelblue'
'linear-gradient(180deg, #FFFFFF 0%, #6284FF 50%, #FF0000 100%)'
```

Some cool colors and gradients can also be found on [cssgradient.io](https://cssgradient.io/).

### Creating the custom app

To be able to share the customized app to your friends check the package.json for the following line:
```
"electron-pack": "electron-builder build -mw"
```

Change it depending on the system your users are using.

Windows: 
```
"electron-pack": "electron-builder build -w"
```
MacOS:
```
"electron-pack": "electron-builder build -m"
```
Linux:
```
"electron-pack": "electron-builder build -l"
```
If you need to provide it for more than one platform you can just concatenate them, eg:

MacOS and Windows: (standard option)
```
"electron-pack": "electron-builder build -mw"
```

#### Note on setup on Windows

It is *not* recommended to use the setup file for Windows. Instead you should provide the win-unpacked folder to your users. 

Removing or updating the installed version on windows requires changes to the registy. If you use the unpacked version the issues do not exist. 

#### Note on Linux

I have not tested the app on linux and will not provide any support for linux-specific problems.