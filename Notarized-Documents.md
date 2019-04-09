### A Quick Example
The easiest way to understand notarized documents is to look an example:
```
[
      $component: [
          $timestamp: <2019-04-09T02:58:27.509>
          $consumer: "Derk Norton"
          $merchant: <https://www.starbucks.com/>
          $amount: 4.95
      ](
          $type: /starbucks/types/Transaction/v2.3
          $tag: #35D2JDFMXS34PA5MQASM5X09NK63JM9F
          $version: v1
          $permissions: /bali/permissions/Public/v1
          $previous: none
      )
      $protocol: v1
      $timestamp: <2019-04-09T02:58:27.512>
      $certificate: [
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
      $signature: '
          6120481SR3CJB39YNKD7VYWFJ42JCRXAQDCDY8GQAF1XWTJW6626D2S5Y412
          03PTBJQWNDBXJ78B06FX24A3SYCVNWQ6NHF01TXV3Y9P7Z5HV7T2
      '
  ](
      $type: /bali/types/Document/v1
  )
```

Notice that the notarized document has the following primary attributes:
 * `$component` - This attribute is the Bali component that makes up the main content being digitally signed. It can even be another notarized document that is nested inside the main document implying that the original component was signed multiple times using different notary keys.
 * `$protocol` - This attribute captures the version of the notary protocol that was used to digitally sign the component.
 * `$timestamp` - This attribute records the date and time (in UTC) the component was digitally signed.
 * `$certificate` - This attribute is a document citation that references the public notary certificate which can be used to validate the authenticity of the digitally signed component.
 * `$signature` - This attribute is a digital signature of the component that was created using the private notary key of the party that digitally signed the component.

The last two attributes make up the _notary seal_ which can be used to verify the authenticity of the notarized document at any time using the notary certificate referenced by the `$certificate` attribute. If the citation references a different notary certificate, or the contents of the notarized document have been modified since it was digitally signed, the `$signature` attribute will not match and the notarized document is not authentic.
