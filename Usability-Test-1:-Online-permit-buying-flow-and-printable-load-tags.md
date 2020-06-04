## Goal of this research
We wanted to explore what a MVP, end-to-end online firewood permitting process could look like with permit purchasers to better understand: 
* How well does the general task flow we’ve designed enable firewood permit purchasers to get their permits?
* Does our MVP empower users to safely and legally collect firewood from the forest? Do we give them what they need to be legally in compliance?
* How do permit purchasers feel about nailing a print-at-home permit to their load of firewood? 

## Key documents
* Prototype of an online firewood permit purchasing UI
  * [Invision link, for participants](https://gsa.invisionapp.com/share/R3VA86RNPWK)
  * [Invision export, with annotations](https://github.com/USDAForestService/USFS-timber-permitting/blob/master/docs/design-deliverables/online-timber-permitting-ui/2019-12--mvp-usability-test/FS%20Timber%20MVP1--invision-export-with-annotations.pdf)
  * [Design assets](https://github.com/USDAForestService/USFS-timber-permitting/tree/master/docs/design-deliverables/online-timber-permitting-ui/2019-12--mvp-usability-test)
* [Interview protocol](https://github.com/USDAForestService/USFS-timber-permitting/blob/master/docs/Timber%20permitting%20-%20usability%20test%20plan.pdf) 

### About the prototype
This prototype assumes a future where users can find and buy many kinds of USFS permits online. The current open forest site provides only Christmas tree permits.

It is still to be decided which permits would be available on such a site and how users would come to such a site. Here are a few possible scenarios: 

1. Users can access information on all forest product permit types (free use and charge permits) for ALL forests. Some forests would be able to sell certain permits online, others may stop at informational pages. 
1. Users can access all forest product permit information (Christmas trees, mushrooms, firewood, etc) for ALL forests. Some forests would be able to sell certain permits online, others may stop at informational pages. 
1. Users can access participating forest products (Christmas trees, firewood) for participating forests.

## Design hypotheses
### Parity with Christmas tree permits
Going into this design round, we wanted to explore if the basic flow of Christmas tree permitting would work for firewood permits. We used the Christmas tree task flow as a base and added adjustments as needed to account for the unique compliance and program needs of firewood programs.

### Self-print load tags
While we plan to pilot with forests that have simpler firewood programs and may not require load tags, we chose to integrate a printable load tag into this round so that we could identify where the concept needed to be introduced and explained. We also shared initial load tag designs with Forest Service staff and collected their feedback. 

## Research logistics
Participants were interviewed via video over Google Meet and shared their screen while navigating the Invision prototype.

## Participants
Four usability session participants — some current or former Forest Service employees — used low-fidelity prototypes of an online application designed to help them get a firewood permit and self-printed load tag.

### Limitations
We had three no-shows that we’re chalking up to the holidays. Four participants isn’t an ideal number for a usability round, however we were able to learn quite a bit.

## Findings

### Overall usability
Displaying big blocks of text lulled some. Important conditions and load tag concepts (including the need for a marker and zip-top bag) were lost. Consider breaking up groups of conditions with introductory or explanatory images.

The progress bar at the top slows considerably (i.e. purchasers are on “permit details” for at least four pages) when used to describe the current process. We should keep an eye on this as the flow evolves and ensure the process feels like it’s speeding up as it progresses.

#### On breadcrumbs
* When do breadcrumbs and progress bar become the same thing? Do we need both?
* Should the progress bar be more about the time of each section? When should it start?

### U.S. map
There have been discussions about previewing where forests are on a map after a user selects a forest. This could help users see if they are selecting the correct forest. This could be particularly useful if the site is searching lots of forests across the country. This could also be helpful for a pilot to easily know if you are looking in the right pilot area (e.g., if I'm in FL but all map points are in WY, I may opt out).

### Forest and permit selection
One participant expected the forest and permit selection to both happen on the same first page.

Some participants expected to see all the permits available, including free use and commercial, up front on the forest page. Also, an explanation that any resale requires a commercial permit.

### Permit conditions
One participant, a Forest Service employee, mentioned firewood harvesters taking wood from decks because they had seen wood sitting in the same place "for years" not understanding that the wood is being removed and replenished by legal operators of a timber sale.

Some forests had species/diameter restrictions and knowledgeable participants expected to see them. Some forests sell firewood permits by ccf instead of cords. Is CCF a widely-used USFS firewood measure? Do permittees think about it in that way?

Permits have a decreasing purchase value as the year goes on (i.e. a permit bought in December often can only be used for a month).

#### Equipment you'll need
This section could act as a checklist of things you'll need to bring with you. A starter list may include:
* A vehicle that you can haul wood in, like a truck or a trailer.
* A chainsaw (including requirements like spark arrestors, etc) 
* Your permit
* Your tags
* Cutting map
* Info sheet
* A nail and hammer, or staple gun, to affix the load tag to your load
* A pen to fill our your product quality report

If you have print-out tags,
* A marker to fill out your tag
* A zip-top bag to put your completed tag inside

#### What to expect
This section could be used to describe that firewood gathering is a laborious process, and people often do it in a group. This area could also set expectations on the number of trips they may need to take to collect their full permitted amount.

##### How many tags do you need?
This section can explain how to measure the load for a certain vehicle size, and how many tags they should use.

#### Using your firewood
Some forests provide guidance on storing and "seasoning" wood. That guidance could live here. This could be important information for users who rely on firewood for heat. However, it would be interesting to know where users currently get this information.

#### How to plan your trip
This section may evolve as more research is done. But our current thinking is this section can provide guidance on how to plan your trip. Possible conditions include:
* Don't rely on GPS (also on xmas tree permits)
* Tell a friend where you are going (also on xmas tree permits)
* Check the weather and fire prevention level
* Check the map and the latest timber sales to make sure where you are planning to go is open for firewood cutting
* Make sure you have what you need (see equipment link)

### Personal information
Some participants expected to enter vehicle information. Consider explaining that the permit is tied to the human, not the vehicle.

One participant expected to not have to reenter personal information during payment since it was entered earlier. (We didn't dig into the payment process; the participant came up with that alone.)

Email capture and storage could be a possible opportunity to notify people about changes. This could especially help permittees in forests that don’t have info sheets.

### Self-printed load tags
Some participants mentioned wanting more tags per piece saying it'd be a lot of paper to even just hit the cord minimums.

The tools needed for validating and applying self-printed load tags to the load were often missed. Load tag affixing gear (marker, nail, hammer, bag) was expected in the “what you need” section.

### Login.gov and Pay.gov
[Note: The team is continuing to evaluate login.gov as a tool to verify permit purchasers' identity. For the purposes of this short usability test, we showed the login.gov starter screen and discussed what they expected to happen.]

They expect information entered during authentication (e.g. name, address) to be pre-populated when they come back.

For our last participant, we experimented with a "secured by login.gov" footnote to the "Buy a firewood permit" button to smooth the way to the login.gov process. We did not observe a noticeable difference with that participant. More testing is needed on how users perceive the relationship between login.gov and the USFS.

There was surprise that Pay.gov allows ACH transfers. We may want to explain the Pay.gov roundtrip before it happens.

[Note: We also learned about login.gov's ability to pass info to other parts of the app. We still need to understand how folks will feel about the ROI of going through the Login.gov steps. A next step may be to test the actual authentication/verification flow and the fact that info gathered during that step will carry through to pay.gov and also be printed on the permit so that folks will only enter their info once.]

Some participants wanted to see a final list of cost, including any fees, before purchasing.

### Third-person concerns
[Note: We would want to research these concerns with the people they have in mind, but the perception itself is also worth noting.]

There was concern that people more unfamiliar with or leery of technology would not welcome an online process. 

There was also concern about connectivity availability in rural areas and ensuring any online tool was an option along with maintaining the ability to purchase at an office.

Some participants were concerned about a potential loss of personal connection between the permittee and the Forest Service.

An online system was seen as potentially a good system to notify people about changes. This could especially help permittees in forests that don’t have info sheets.

Some terms like “harvesting” were seen as Forest Service jargon and not common language.

## Recommendations
### Organization
* Be clear early in the process about who the permit covers. On forests where the permit is tied to the human—not the vehicle—state that explicitly.
* Depending on the size and scope of the list of forests, this may do better as a type-ahead search, perhaps one that would let you match by name, or search by proximity to cities or zip codes.
* Reorganize the permitting flow to avoid repetition where possible.
* If no permits are available at the time, alternative language would be: "Firewood season has ended. Season reopens Jan 1, 2020." with the button being dark gray instead of green.
* Right before “Continue to checkout”, state the final cost and explain what happens during the the Pay.gov round trip.
* State all the load tag affixing gear (marker, nail, hammer, clear bag) in the “What you need” section.
* Make the later steps shorter than the earlier ones so the process feels like it is speeding up toward the end.

### Readability
* Write all conditions and instructions in plain language.
* Break up big chunks of conditions with examples or explanatory images (e.g., photographs of restricted species, paint used to mark timber sales, and an affixed load tag).
* In the description of cost, in-page link "(number) cords of wood" to the "measuring your load" section with details on what a cord is.

### Printing load tags
* State up front the need for a printer.
* Reduce the amount of paper needed for load tags by either putting more than one tag per piece of paper or a variable load tag harvest amount (i.e., printing ¼-cord, ½-cord, or 1-cord tags).
* Provide explanation of why this document exists and why it is important. (Perhaps Woodsy or Smokey could help? Probably Smokey given firewood context?)
* Swap month and date.
* Should the "face outward" quadrant have a note on it that this is the section to display outward?
* Consider forest elements for patterns