# Support Matrix of OpenStack Drivers, Storops and Array
- [Support Matrix of OpenStack Drivers, Storops and Array](#support-matrix-of-openstack-drivers-storops-and-array)
  - [Latest Support Matrix](#latest-support-matrix)
    - [Unity Cinder Driver, Storops and Unity](#unity-cinder-driver-storops-and-unity)
    - [VNX Cinder Driver, Storops and Unity](#vnx-cinder-driver-storops-and-unity)
    - [Unity Manila Driver, Storops and Unity](#unity-manila-driver-storops-and-unity)
    - [VNX Manila Driver, Storops and Unity](#vnx-manila-driver-storops-and-unity)
  - [Guideline](#guideline)
    - [Storops and Unity](#storops-and-unity)
      - [Rule 1. Try best NOT to change the API and object fields of `Storops` even when Unity REST API and/or type field change.](#rule-1-try-best-not-to-change-the-api-and-object-fields-of-storops-even-when-unity-rest-api-andor-type-field-change)
      - [Rule 2. If have to change the API or object fields of `Storops`.](#rule-2-if-have-to-change-the-api-or-object-fields-of-storops)
    - [Storops and OpenStack Drivers](#storops-and-openstack-drivers)
      - [Rule 1. Increase `major`, `minor` or `patch` of driver's version `x.y.z` every time you add a feature and fix a bug to OpenStack driver.](#rule-1-increase-major-minor-or-patch-of-drivers-version-xyz-every-time-you-add-a-feature-and-fix-a-bug-to-openstack-driver)
      - [Rule 2. If the `major` version of `Storops` doesn't change, OpenStack drivers support all the Unity OE supported by that version of `Storops`.](#rule-2-if-the-major-version-of-storops-doesnt-change-openstack-drivers-support-all-the-unity-oe-supported-by-that-version-of-storops)
      - [Rule 3. If the `major` version of `Storops` increases, add `switch` case in driver to handle the logic of different API in different `Storops` versions.](#rule-3-if-the-major-version-of-storops-increases-add-switch-case-in-driver-to-handle-the-logic-of-different-api-in-different-storops-versions)

## Latest Support Matrix

### Unity Cinder Driver, Storops and Unity
![support-matrix](./images/openstack-storops-unity-support-matrix.png)

### VNX Cinder Driver, Storops and Unity
TODO

### Unity Manila Driver, Storops and Unity
TODO

### VNX Manila Driver, Storops and Unity
**N/A**, because VNX Manila does **NOT** use `Storops`.

## Guideline
### Storops and Unity
`Storops` is tightly coupled with `Unity` OE. It could help hide the Unity REST API or type fields change from its client, like Cinder driver.
#### Rule 1. Try best NOT to change the API and object fields of `Storops` even when Unity REST API and/or type field change.
There are lots of way to keep Storops API unchange in current implementation, like decorating with `@version`.

#### Rule 2. If have to change the API or object fields of `Storops`.
1. Create a new branch for old version `x.y.z`.
2. Increase the `major` version `x` to `x+1`.
3. Any bug found in `x.y.z` or `x+1.y.z` need to evaluate and backport to the other branches.

For example, say that we are developing `Storops` `1.0.9` which supports fro `Nighthawk` and `Osprey`. When it comes to `Condor`, we found that some REST API change which cause `Storops` API change (not applicable for rule #1). Then we need to:

1. Create a branch for `Nighthawk` and former release, named `nighthawk-former`.
2. Change the version on `develop` branch to `2.0.0`.
3. Someday a bug is filed on `1.0.9`, we need to fix it on branch  `nighthawk-former` and `develop`.

The support matrix would be like below someday:

| Storops \ Unity | BBB 5.2 | AAA 5.1 | Condor 5.0 | Nighthawk 4.5 | Osprey 4.4  |
|:---------------:|---------|---------|------------|---------------|-------------|
|      1.3.26      |         |         |            | ✅             | ✅           |
|      2.1.5      |         | ✅       | ✅          |               |             |
|      3.0.2      | ✅       |         |            |               |             |

### Storops and OpenStack Drivers
OpenStack drivers including `Cinder` and `Manila` should only depend on `Storops`.

#### Rule 1. Increase `major`, `minor` or `patch` of driver's version `x.y.z` every time you add a feature and fix a bug to OpenStack driver.
1. Increase major version `x` when OpenStack version changes, like from `Rocky` to `Stein`.
2. Increase minor version `y` when add/backport a feature.
3. Increase patch version `z` when fix/backport a bug.

#### Rule 2. If the `major` version of `Storops` doesn't change, OpenStack drivers support all the Unity OE supported by that version of `Storops`.

Necessary tests may be needed to test on different Unity OE if you've just done the hidden of some Unity REST API change in storops.

#### Rule 3. If the `major` version of `Storops` increases, add `switch` case in driver to handle the logic of different API in different `Storops` versions.

For example, say that we are developing Cinder driver of `Rocky` release for Unity `Nighthawk`. When `Condor` comes and `Storops` `2.0.0` releases for it, you could need below logic in Cinder driver:
```python
# Source code file of OpenStack driver

if storops.version < '2.0.0':
    # for storops Nighthawk and former.
else:
    # for storops Condor and latter.
```

The support matrix would be like below someday:

| Storops \ Unity Cinder | Stein 5.* | Rocky 4.* | Queens 3.* | Pike 2.* | Ocata 1.* | Newton 0.5.* |
|:----------------------:|-----------|-----------|------------|----------|-----------|--------------|
|          1.3.26        |           | ✅         | ✅          | ✅        | ✅         | ✅            |
|          2.1.5         | ✅         | ✅         | ✅          | ✅        | ✅         |              |
|          3.0.2         | ✅         | ✅         |            |          |           |              |
