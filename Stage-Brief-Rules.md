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
| IPSC Paper No Shoot Target | All Disciplines |
| IPSC Universal Paper Target | Rifle, Shotgun |
| IPSC Universal Paper No Shoot Target | Rifle, Shotgun |
| IPSC Mini Paper Target | All Disciplines |
| IPSC Mini Paper No Shoot Target | All Disciplines |
| IPSC Micro Paper Target | Mini-Rifle, Action Air |
| IPSC Micro Paper No Shoot Target | Mini-Rifle, Action Air |
| IPSC Popper Target | All Disciplines |
| IPSC Popper No Shoot Target | All Disciplines |
| IPSC Mini Popper Target | All Disciplines |
| IPSC Mini Popper No Shoot Target | All Disciplines |
| IPSC Metal Plate Target | All Disciplines |
| IPSC Metal Plate No Shoot Target | All Disciplines |


Included with the target types will be the ability to set whether a certain number of targets are bobbers (moving targets). If the target type is set as a bobber, a descriptor will be asked on how it is activated and by what (a generic description can be provided to streamline this detail). If so, the following options will be provided to help dictate the stage brief:
- Disappearing
- Non-disappearing
