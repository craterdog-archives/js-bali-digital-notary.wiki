<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### A Quick Example
The easiest way to understand document citations is to look an example:
```
[
    $protocol: v2
    $tag: #HSPJ9GJ347D6D294YS0R6TQW33GDCSRS
    $version: v1
    $digest: '
        4N4VC1SWN3VWWX3QDH0AJD1MNQ7MNPK7VX0RHLLV376B5RZML0Q7Z05SAR11
        2PJFZXMX5JSTZ9R5XRHRQMXG95BRWTB74LYXTAXT1P8
    '
]($type: /bali/notary/Citation/v1)
```

Document citations are used to reference a notarized document in a way that ensures that the notarized document
cannot be changed after the citation was created without the changes being detected. Each document citation has
the following primary attributes:
 * `$protocol` - This attribute captures the version of the notary protocol that was used to generate the citation.
 * `$tag` - This attribute uniquely identifies the cited document.
 * `$version` - This attribute determines which version of the notarized document was cited.
 * `$digest` - This attribute captures a unique _fingerprint_ for the cited document that can be reproduced at
any time to verify that the contents of the document have not changed.

The digital notary uses a special algorithm when generating the `$digest` attribute that makes it so that if
even a single character is changed in the referenced document, the `$digest` attributes is completely different.
Therefore, any two citations that cite the same version of the same document must be identical.
