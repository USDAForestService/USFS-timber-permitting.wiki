There are parts of this project that we know will need additional attention in the future. 

# For MVP

## Identity verification

### The problem
Frontliners are required to verify users' identity when they purchase a firewood permit. The team has explored login.gov for handling identity verification online, which is approved and used for [the online special use permits pilot site](https://openforest.fs.usda.gov/mbs). To verify identity on login.gov, users must create an account (authorization) and then verify their identity (identity proofing) on the login.gov website.

Currently, the login.gov process looks and feels different from Open Forest, and takes considerable effort from users to complete. Assuming an online firewood permitting site uses login.gov, it would need to:

* Communicate that login.gov is a trusted government resource that is used by the Forest Service
* Prepare users to see login.gov during their firewood purchasing journey
* Set the appropriate expectations with users when they start the login.gov authentication and identity proofing process

### What we've done so far
* Learned more about what the account authorization and identity proofing flow looks like on login.gov.
* [Looked at how other login.gov partners introduce login.gov](https://app.mural.co/t/gsa6/m/gsa6/1576856402736/51bd7ea20e81b6a87e698a91e27cb342bb425064), and saw divergent approaches. Some mentioned login.gov by name, while others gave no indication that the user would go to a different website.
* [Experimented with different button styles that preview login.gov branding](https://github.com/USDAForestService/USFS-timber-permitting/blob/master/docs/design-deliverables/online-timber-permitting-ui/logingov-intro/FS%20MVP1--login.gov-preview-buttons.jpg) before users are redirected to a new website. 
* [Investigated other identity proofing companies](https://docs.google.com/spreadsheets/d/1PcHE83oxaQkCO_pSmyiUkiILsUsF_vJrGrl_MUksuug/edit#gid=0) 

## Printable load tag design
### The problem
Firewood load tags are an essential tool for law enforcement officers (LEOs) in many national forests. They signal to LEOs that a driver has purchased a permit and help prevent unnecessary traffic stops. In a future where firewood permits are purchased online, we investigated how a printable load tag could operate. 

A printable load tag would require permit purchasers learn how to tag their loads in a new way and for LEOs to recognize a valid printable load tag. It would need to:
* Be enforceable by LEOs.
* Provide clear, reasonable instructions that give permit purchasers the information they need to fill out and attach the tag to their load properly.
* Incorporate fraud prevention methods into the tag's design and delivery that make it difficult to copy. 

### What we've done so far
* [Investigated which forests require load tags, and which do not.](https://docs.google.com/spreadsheets/d/1LdM8-_CiSSteyzNRm2gF0Hy5SaZVtyRaeRlVj_Lqezw/edit#gid=0)
* [Designed an initial printable load tag](https://github.com/USDAForestService/USFS-timber-permitting/blob/master/docs/design-deliverables/printable-load-tags/2019-12--mvp-usability-test/FS%20MVP1--11.0--Printable-load-tag.png) and [tested it with users](https://github.com/USDAForestService/USFS-timber-permitting/wiki/Usability-Test-1:-Online-permit-buying-flow-and-printable-load-tags). We learned that we need clearer instructions on what permit purchasers need to attach the tag to their load. [We also got helpful feedback from other 18F designers on how we might improve instruction visuals and the tag's layout.](https://app.mural.co/t/gsa6/m/gsa6/1576278051923/de110b46bfa9ef3ac6715ac7057f952d8b3ea65f)
* [Got feedback from FS LEOs and legal staff for on our initial printable load tag design](https://docs.google.com/document/d/1vz6A0pETZShtSnbMCgWyILFdJZVkYlZb5caZFQ45gHE/edit?folder=1OlKHs8CMYMtryyLuij2pFpcm1fu1aqaD#heading=h.h4gb2cawjsha)
* Started to investigate high contrast pattern tiles that could signal a valid permit to LEOs from a distance. This would need to be tested under real world scenarios (is it identifiable on the back of a moving vehicle) and design specs would then be needed to develop a library of tiles to provide enough distinct patterns for different forests and years. 

# For future states

## Interactive firewood cutting maps
_This is slated for release 3_

### The problem

### What we've done so far