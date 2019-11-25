![Logo](docs/images/CraterDogLogo.png)

### A Quick Example
The easiest way to understand document citations is to look an example:
```
[
    $protocol: v1
    $timestamp: <2019-04-09T02:58:27.501>
    $tag: #8S04J0PC7354M5LKBAYKZX42Z0TKMV35
    $version: v1
    $digest: '
        A1VLWA97AZVPRCBLKT5SR00AMG4JY948RCYCLGZPVCCM0400HMAH48CJ2R7Q
        WAXV1N0TTGLQ1878DW05MYP18MQDSZ46VZWA0GDY828
    '
](
    $type: /bali/types/Citation/v1
)
```

Document citations are used to reference a notarized document in a way that ensures that the notarized document cannot be changed after the citation was created without the changes being detected. Each document citation has the following primary attributes:
 * `$protocol` - This attribute captures the version of the notary protocol that was used to generate the citation.
 * `$timestamp` - This attribute records the date and time (in UTC) the document citation was generated.
 * `$tag` - This attribute uniquely identifies the cited document.
 * `$version` - This attribute determines which version of the notarized document was cited.
 * `$digest` - This attribute captures a unique _fingerprint_ for the cited document that can be reproduced at any time to verify that the contents of the document have not changed.

The digital notary uses a special algorithm when generating the `$digest` attribute that makes it so that if even a single character is changed in the referenced document, the `$digest` attributes is completely different.
