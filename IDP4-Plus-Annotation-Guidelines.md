IDP4+ corpus == original IDP4 corpus + nala corpus (corpus created in the nala project)

* [Use all original IDP4 guidelines](https://www.tagtog.net/jmcejuela/IDP4/-settings) (Contact @jmcejuela if these are not open sourced yet)

## Extra within this project

* As a rule of thumb: if in doubt include as much information as possible for the annotation

* Do annotate Gene markers
  * ```microsatellite marker "D20S829"```

* When there are words that add information about the mutation like "conserved" or "nonconservative", they should be added.

* [`[...]truncation of the N-terminal tail[...]`](https://www.tagtog.net/jmcejuela/nala/pool/a8hkQEWXc7gXDcDH0Gl_o7A6KJla-22497996) partly deleted proteins, where the part is specified (e.g. n-terminal) should be added

* [`deletion of the PALS1-binding domain` of ezrin](https://www.tagtog.net/jmcejuela/nala/-search/deletion%20of/aSUy6ywdCDPGXN08SiC2F_jvbe_u-15677456) annotate deletion of PPR domains or parts

* [`deletion of ciliary Arl13b`](https://www.tagtog.net/jmcejuela/nala/-search/e_2:deletion/alGG3yvHORZj8A5BtBvK.U83bcUi-23817546) include gene name as part of mutation and any words in between

* [`*G to A transition in exon 9* leading to a *Gly to Arg substitution at amino acid position 420*`. G420R has been reported previously with a `G to C transversion`](https://www.tagtog.net/jmcejuela/nala/pool/aMgcsVpNHLCQpRAz4qN7zwx5cH4m-12900899) should be separated into `G to A transition in exon 9`and `Gly to Arg substitution at amino acid position 420`; `G to C transversion` should be included as well since it is connected and the information is included in the amino acid position 420

* [`C-T substitution at the CpG dinucleotide`](https://www.tagtog.net/jmcejuela/nala/pool/avIt6KRwnMLV4fhW4JojOEFSTPJu-2309708) CpG is vague enough for annotation

* [`Escherichia coli expression plasmid, pHAAD128G`](https://www.tagtog.net/jmcejuela/nala/-search/128G/adZj132VP7tQzkY9BtCAklYKmOBe-2229018) pHAAD128G is not a mutation mention. Take care in reading the documents!