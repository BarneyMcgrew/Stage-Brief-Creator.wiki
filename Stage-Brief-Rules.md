This page will dictate the rules and processes used when deciding on how a stage brief is to be dictated by the applet. The information being used to assist with the creation of these rules are based on the official [IPSC stage information sheet](https://www.ipsc.org/pdf/MatchRegB.pdf) and past experience at Level 3 IPSC matches of varying degrees.

## Stage Number
This factual detail is the first noteworthy item that is dictated by the Range Officer. This data will be input by the user and translated into a sentence that is dictated by the applet resource.

> Data Type: Integer <br>
> Data: "4"<br>
> Resource: "Welcome to stage {data}!" <br>
> Output: "Welcome to stage 4!"

## Range Officer Introductions
This detail is not an official part of the required stage information, however it is an etiquette presented by all ROs as part of the presentation of a stage. This information can be optional and omitted if necessary.

> Data Type: List[String] <br>
> Data: {"Derrick", "James", "Albert", "Meredith"} <br>
> Resource: "My name is {data[0]} and I will be your RO for this stage. You will also have {data[1]} and {data[2]}... supporting me with this stage." <br>
> Output: "My name is Derrick and I will be your RO for this stage. You will also have James, Albert and Meredith supporting me with this stage."

## Targets (Type & Number)
There are a number of specific details regarding targets that need to be addressed here. This is dependent on the type of discipline being used and hence will change based on a setting within the applet prior to reaching this segment of the user's input.

### IPSC Target Types
The following will be the target types that can be dictated, followed by a corresponding number. This will include the discipline of which the target type is expected to appear. 
__NOTE: The setting could be a filter which would allow for all target types to be presented regardless of discipline.

| Target Types | Valid Disciplines |
| --- | --- |
| IPSC Paper Target | All Disciplines |
| IPSC Universal Paper Target | Rifle, Shotgun |
| IPSC Mini Paper Target | All Disciplines |
| IPSC Micro Paper Target | Mini-Rifle, Action Air |
| IPSC A4/A Paper Target | All Disciplines |
| IPSC A3/B Paper Target | All Disciplines |
| IPSC Popper Target | All Disciplines |
| IPSC Mini Popper Target | All Disciplines |
| IPSC Metal Plate Target | All Disciplines |

**NOTE: IPSC Mini Paper Targets and IPSC Mini Poppers are called Action Air Paper Targets and Action Air Poppers under the Action Air discipline filter**

Any and all targets can be presented as no shoot variants when being iterated by the user.

Included with the target types will be the ability to set whether a certain number of targets are bobbers (moving targets). If the target type is set as a bobber, a descriptor will be asked on how it is activated and by what (a generic description can be provided to streamline this detail). If so, the following options will be provided to help dictate the stage brief:
- Disappearing
- Non-disappearing

## Number of scoring hits for paper target (Shotgun only)
If the filter includes Shotgun discipline, the number of scoring hits per paper targets can be changed for each set of paper target types added. (This can also be an override for special stages that iterate only a single shot per target for example)

## Minimum Rounds
The stage brief requires the minimum number of rounds/shots to be declared for the stage. This number will be automatically generated based on the number of targets and types that are iterated above. This will include any changes to the number of scoring hits for paper targets (shotgun only).

## Ammunition Type (Shotgun only)
The shotgun discipline uses a range of ammunition types for each stage which are to be declared for a stage. The following ammunition types can be selected (only one) if the shotgun filter is included.
- Birdshot
- Buckshot
- Slug

## Firearm Ready Condition
The condition of the firearm must be declared and will be described depending on the discipline. The firearm conditions will be as follows:
- Completely Loaded (The user can select the condition not to be in the briefing for this condition)
- Loaded, Chamber Empty
- Completely Unloaded

## Start Position
There are a few default options that can be used based on common stage design principles such as "standing relaxed anywhere in the shooting area". This however can be altered with a few options such as declaring the rule number and the addition of a custom starting position brief to be added instead.

## Time Starts
Normally an audible signal, can be changed to a visual signal, etc... This information can help dictate the procedure and the rest of the brief.

## Procedure
Most stages will have the same description for this brief, "On the audible signal, engage all targets as they become visible". This however can be replaced with a custom description for visual signals and any other requirements. The use of information from target types can also help automate this brief to include activation and other features. This can however be changed by the user at this point.

## Briefing
This is the part of the stage brief that is mostly auto-generated based on the previous information. This section will extend to allow for more information to be provided on top of the auto-generated stage breif.

## Design Notes
This part is the only part of the brief which is not auto generated at all. This custom field will just be an addition at the end of the stage brief.


