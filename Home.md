![Pyramid](https://raw.githubusercontent.com/craterdog-bali/js-bali-digital-notary/master/docs/images/BaliPyramid.png)

### The Bali Digital Notary™

_**WARNING:**_
_This project is still in its early stages and the classes and interfaces to the classes are likely to change._

![Overview](https://raw.githubusercontent.com/craterdog-bali/js-bali-digital-notary/master/docs/images/DigitalNotaryOverview.png)

The _Bali Digital Notary™_ project provides an API that facilitates the digital notarization of components created using the [_Bali Component Framework™_](https://github.com/craterdog-bali/js-bali-component-framework/wiki). Notarized documents are at the heart of the [_Bali Nebula™_](https://github.com/craterdog-bali/bali-project-documentation/wiki), a secure, cloud-based operating system.

### Highlighted Components
The following highlights the various components that are provided by this project:
 * [Notary API](Notary-API) - The _notary API_ is a singleton object that provides an API that allows a client application to digitally notarize and verify components that were created using the [_bali-component-framework_](https://github.com/craterdog-bali/js-bali-component-framework/wiki) module.
 * [Notarized Documents](Notarized-Documents) - A _notarized document_ is a catalog component that contain attributes that can be used to authenticate the contents of the document and confirm that the contents have not been modified since the document was notarized.
 * [Document Citations](Document-Citations) - Similarly, a _document citation_ is a catalog component that contains attributes that can be used to retrieve a specific version of a notarized document and verify that the document has not been modified since the citation for it was created.

Both of these component types work together to ensure that the information stored in the documents is consistent, well integrated, and can be trusted.

### Getting Started
To install the NodeJS package for this project, execute the following command:
```
npm install bali-digital-notary
```
Then add the following line to your NodeJS modules:
```
const notary = require('bali-digital-notary');
```

Check out the example code [here](Code-Examples).

### Contributing
Project contributors are always welcome. Create a [fork](https://github.com/craterdog-bali/js-bali-digital-notary) of the project and add cool new things to the framework. When you are ready to contribute the changes create a subsequent ["pull request"](https://help.github.com/articles/about-pull-requests/). Any questions and comments can be sent to craterdog@gmail.com.
