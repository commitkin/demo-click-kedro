# Click and Kedro compatibility replay

[Commitkin](https://www.commitkin.com) runs downstream tests against library pull requests.
This independent historical demo supplies Click to [two original Kedro CLI tests](https://github.com/commitkin/demo-kedro-click).
It does not represent a check on the original PR or an endorsement by either project.

The base copies the package, build inputs, changelog and exception documentation from
[08a7bc6d](https://github.com/pallets/click/commit/08a7bc6d2a2af02268b09b3b5fd8079546c81c03).
The demo branch applies the complete diff from [fc518e41](https://github.com/pallets/click/commit/fc518e41218b447e875fe27244ae692c269bcb77)
in [Click #3818](https://github.com/pallets/click/pull/3818).
Both manifests say 8.5.0. These builds come from source, distinct from the published wheels.
The consumer workflow normalizes file timestamps so we can compare wheel hashes with a separate control.
