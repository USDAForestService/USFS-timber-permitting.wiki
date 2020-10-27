There are parts of this project that we know will need additional attention in the future. 

# For MVP

## Identity verification

### The problem
Frontliners must verify users' identity when they purchase a firewood permit. The team explored using login.gov to handle online identity verification, which is approved and used for [the online special use permits pilot site](https://openforest.fs.usda.gov/mbs). To verify identity with login.gov, users must create an account (authorization) and then verify their identity (identity proofing) on the login.gov website.

Currently, the login.gov process looks and feels different from Open Forest, and takes considerable effort from users to complete. Assuming an online firewood permitting site uses login.gov, it would need to:

* Communicate that login.gov is a trusted government resource that is used by the Forest Service
* Prepare users to see login.gov during their firewood purchasing journey
* Set the appropriate expectations with users when they start the login.gov authentication and identity proofing process

### What we've done so far
* Learned more about what the account authorization and identity proofing flow looks like on login.gov.
* [Looked at how other login.gov partners introduce login.gov](https://app.mural.co/t/gsa6/m/gsa6/1576856402736/51bd7ea20e81b6a87e698a91e27cb342bb425064), and saw divergent approaches. Some mentioned login.gov by name, while others gave no indication that the user would go to a different website.
* [Experimented with different button styles that preview login.gov branding](https://github.com/USDAForestService/USFS-timber-permitting/blob/master/docs/design-deliverables/online-timber-permitting-ui/logingov-intro/FS%20MVP1--login.gov-preview-buttons.jpg) before users are redirected to a new website. 
* [Investigated other identity proofing companies](https://docs.google.com/spreadsheets/d/1PcHE83oxaQkCO_pSmyiUkiILsUsF_vJrGrl_MUksuug/edit#gid=0) 
* [Mock-up of 'Buy a firewood permit' branded with Login.gov](https://github.com/USDAForestService/USFS-timber-permitting/issues/110)
* Usability testing is needed: If Login.gov is required for use, then usability testing should occur after implementation, as it will better represent the login/checkout flow, and changes to the design would be minor. If Login.gov is only optional, usability testing should occur prior to implementation based on the hypothesis that it may be too significant a hurdle for people interested in purchasing a permit:How do users perceive the relationship between login.gov and the USFS.

## Printable load tag design
### The problem
Law enforcement officers (LEOs) use load tags to enforce regulations in many national forests. Load tags signal to LEOs that the driver purchased a permit and help prevent unnecessary traffic stops. In a future where firewood permits are purchased online, we investigated how a printable load tag could operate. 

If load tags were printable, permit purchasers would need to learn how to tag their loads in a new way and LEOs would need to learn how to recognize valid printable load tags. These load tags would need to:
* Be enforceable by LEOs.
* Provide clear, reasonable instructions that give permit purchasers the information they need to fill out and attach the tag to their load properly.
* Incorporate fraud prevention methods into the tag's design and delivery that make it difficult to copy. 

### What we've done so far
* [Investigated which forests require load tags, and which do not.](https://docs.google.com/spreadsheets/d/1LdM8-_CiSSteyzNRm2gF0Hy5SaZVtyRaeRlVj_Lqezw/edit#gid=0)
* [Designed an initial printable load tag](https://github.com/USDAForestService/USFS-timber-permitting/blob/master/docs/design-deliverables/printable-load-tags/2019-12--mvp-usability-test/FS%20MVP1--11.0--Printable-load-tag.png) and [tested it with users](https://github.com/USDAForestService/USFS-timber-permitting/wiki/Usability-Test-1:-Online-permit-buying-flow-and-printable-load-tags). We learned that we need clearer instructions on what permit purchasers need to attach the tag to their load. [We also got helpful feedback from other 18F designers on how we might improve instruction visuals and the tag's layout.](https://app.mural.co/t/gsa6/m/gsa6/1576278051923/de110b46bfa9ef3ac6715ac7057f952d8b3ea65f)
* [Got feedback from FS LEOs and legal staff for on our initial printable load tag design](https://docs.google.com/document/d/1vz6A0pETZShtSnbMCgWyILFdJZVkYlZb5caZFQ45gHE/edit?folder=1OlKHs8CMYMtryyLuij2pFpcm1fu1aqaD#heading=h.h4gb2cawjsha)
* Started to investigate high contrast pattern tiles that could signal a valid permit to LEOs from a distance. This would need to be tested under real world scenarios (is it identifiable on the back of a moving vehicle) and design specs would then be needed to develop a library of tiles to provide enough distinct patterns for different forests and years. 
* [Load tag design for firewood gathering](https://github.com/USDAForestService/USFS-timber-permitting/issues/181) was tested with LEOs and based on findings needs adjustments, which should then be tested. 
* Load tags also need to be tested with permit purchasers to understand whether they can successfully use them (print, fold, know how to notch the tag, what to write on the tag & when, and where to put the load tag).

# For future states
## Forest and permit selection
### The problem
Open Forest has experimented with adding more permit types to its platform, including [Christmas trees](https://openforest.fs.usda.gov/christmas-trees/forests), [special use permits](https://openforest.fs.usda.gov/mbs) and firewood permits, which was the focus of this project. With more permits becoming available online, we questioned if there would be a future where users could find and buy many kinds of USFS permits online from one website.

A few questions that need more investigation:
* What sort of permits would users expect from such a site and how does that align with how the forest service categorizes permit types? Would it be...
  * Information on all forest product permit types (free use and charge permits)?
  * Information on all noncommercial forest product permit types? (aka, permits to collect items for personal use, rather than resale)
  * Information for only the permit types that are available online?
* How many forests would be included on such a site? Could users look up permit information for any forest, forests within a specific region or only pilot forests?

### What we've done so far
* Talked with frontliners and permit purchasers about if folks purchased many kinds of permits. [In our topline from the Mt. Hood trip](https://docs.google.com/document/d/10vRxdRZ47lHz-XDguwygWlwZKQ0l9LP3lMt9b2zdoZ8/edit#heading=h.wrajb8kr9r53), we heard that members of the public often don't know what forest products they can collect and what requires a permit.
* Sketched ideas for what a forest product permit search could look like. We did [one version when we visited Mt. Hood](https://github.com/USDAForestService/USFS-timber-permitting/blob/master/docs/design-deliverables/online-timber-permitting-ui/2019-10--field-trip-mt-hood/fieldtrip1--home-search-permit-forest.pdf), and [one while testing an initial online firewood permit MVP](https://github.com/USDAForestService/USFS-timber-permitting/blob/master/docs/design-deliverables/online-timber-permitting-ui/2019-12--mvp-usability-test/FS%20Timber%20MVP1--all-screens.pdf). 


## Interactive firewood cutting maps
_This is slated for release 3_

### The problem
Members of the public often ask frontliners if they are allowed to cut in a specific area when purchasing their permits. [Many firewood permit purchasers who we met during our Mt. Hood field trip](https://github.com/USDAForestService/USFS-timber-permitting/wiki/Field-trip-1:-Observing-frontliners-and-fuelwood-permit-purchasers-at-Mount-Hood) came to a Forest Service office asking if a specific area where they had seen a downed tree was cleared for firewood cutting. Often, they asked for the frontliner's help to locate a location on a paper map and determine if they could cut there.

Providing online, interactive firewood cutting maps could help permit purchasers lookup locations more easily than printed maps. They could also help communicate conditions that change throughout the year that affect an area's cutting status, like research restrictions, timber sales or fire prevention levels. 

A few questions that need more investigation:
* What sort of maps does the Forest Service currently provide online? How are they maintained?
* How would users want to "place" themselves within a map of a forest? Would they use road numbers, landmarks, coordinates or other methods to navigate the map?

### What we've done so far
* [We did some exploratory sketches of what it could look like to look up a location on an online firewood cutting map.](https://github.com/USDAForestService/USFS-timber-permitting/tree/master/docs/design-deliverables/online-timber-permitting-ui/map-lookup) This was descoped from MVP and has not yet been tested with users. 