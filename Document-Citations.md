### A Quick Example
The easiest way to understand document citations is to look an example:
```
[
    $protocol: v1
    $timestamp: <2019-02-24T22:45:24.059>
    $tag: #N214BBTBG3ABM842X3LZS9VPHYRQ9A6G
    $version: v2.4
    $digest: '
        13TB39GYH7SK44F9V552PZ1A4YD3A62RDJ8DJMD48GM1WCJB15FJ16K7B4X3
        78S943TAYCPVK1HYKAZK4GR5GVD0SPVXNT58T9B65V8
    '
]
```

Document citations are used to reference a notarized document in a way that ensures that the notarized document cannot be changed after the citation was created without the changes being detected. Each document citation has the following primary attributes:
 * `$protocol` - This attribute captures the version of the notary protocol that was used to generate the citation.
 * `$timestamp` - This attribute records the date and time (in UTC) the document citation was generated.
 * `$tag` - This attribute uniquely identifies the cited document.
 * `$version` - This attribute determines which version of the notarized document was cited.
 * `$digest` - This attribute captures a unique _fingerprint_ for the cited document that can be reproduced at any time to verify that the contents of the document have not changed.

The digital notary uses a special algorithm when generating the `$digest` attribute that makes it so that if even a single character is changed in the referenced document, the `$digest` attributes is completely different.
