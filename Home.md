![Pyramid](https://raw.githubusercontent.com/craterdog-bali/js-bali-digital-notary/master/docs/images/BaliPyramid.png)

### The Bali Digital Notary™

_**WARNING:**_
_This project is still in its early stages and the classes and interfaces to the classes are likely to change._

The _Bali Digital Notary™_ project provides an API that facilitates the digital notarization of components created using the [_Bali Component Framework™_](https://github.com/craterdog-bali/js-bali-component-framework/wiki). Notarized documents are at the heart of the [_Bali Nebula™_](https://github.com/craterdog-bali/bali-project-documentation/wiki), a secure, cloud-based operating system.

A notarized document has several attributes that make it easy to electronically verify the authenticity of the component being notarized. These attributes include the following in addition to the actual component:
 * a digital signature of the contents of the notarized document which is proof that document was notarized by a specific party and hasn't been modified since it was digitally notarized
 * a document citation to the notary's public certificate which can be used to validate the digital signature

A document citation also contains attributes that may be used to retrieve the cited document and verify that it hasn't been modified.

This project provides all of the JavaScript/NodeJS modules that are required to digitally notarize documents and validate that those documents are authentic.

### A Quick Example
The easiest way to understand notarized documents is to look some examples:
```
[
    $protocol: v1
    $previous: [
        $protocol: v1
        $tag: #3K3AFLJNYQ2M3VKFGL3JJYY9CYV5BHSL
        $version: v2.3
        $digest: '
            JB2NG73VTB957T9TZWT44KRZVQ467KWJ2MSJYT6YW2RQAYQMSR861XGM5ZCD
            CPNJYR612SJT9RFKHA9YZ5DJMLYC7N3127AY4QDVJ38
        '
    ]
    $component: [
        $transactionId: #7CX9WQ0MNDKL65H12KYA1LB3XYB02VDR
        $timestamp: <2019-02-23T00:50:50.185>
        $consumer: "Derk Norton"
        $merchant: <https://www.starbucks.com/>
        $amount: 4.95
    ](
        $tag: #3K3AFLJNYQ2M3VKFGL3JJYY9CYV5BHSL
        $version: v2.4
    )
    $citation: [
        $protocol: v1
        $tag: #5ZP0WTWWDZGKKX7PRTNB6AJMQYZFPGN8
        $version: v1
        $digest: '
            G7FB3NQZV3PY1D7ZLPGYTK68VLPPL4HD1F3RA3LT4X9LKDG87SN404PZCNQ6
            PQM0AA6L3JNJR5WX0S2QP31V7WG6FBJKRXDZWW27F30
        '
    ]
    $signature: '
        612H4880P8VKT9SQW5TZNQ901T5DMWTJ83MYM5WMGB5T9MP8YV47XN1XXMAH
        481F8LA94F2HMG7QHMJYFY2B832B2BZ0VW7FCQ62WB4QK9TX2DGFK0
    '
]
```

Notice that the notarized document has the three main attributes discussed above: the component being notarized; a digital signature created by the private notary key; and a document citation to the public notary certificate that can be used to validate the notarized document.

And speaking of document citations, we can create a document citation for the example notarized document:
```
[
    $protocol: v1
    $tag: #3K3AFLJNYQ2M3VKFGL3JJYY9CYV5BHSL
    $version: v2.4
    $digest: '
        SAYP6H5KLZK12FCTZ4G8VT416WBMRW5VCS6V5ALX7LZD1Y6X7SYTT0FPRRAP
        ZAG8A5V0FBKCC0J0AFT21J654RLQNMF3PNX2FKH4VK0
    '
```

Notice that both the notarized document and each document citation contains a `$protocol` attribute. This is the version of the notarization protocol used by the notary that created the notarized document and document citations.

### Module Components
This module consists of an API that operates on two main Bali Component Framework™ based component types:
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
