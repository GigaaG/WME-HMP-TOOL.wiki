## Below some predictable questions with the answer.

**1. Some hmp's are already imported?** <br>
Yes, there are already government agencies (Veiligheidsregio's) that use Waze to navigate. They imported the hmp's themselves. These can be checked.

**2. Some hmp's are imported twice?** <br>
All hmp's were obtained from the Rijkswaterstaat (Department of Waterways and Public Works) database. There are hmp's that occur twice. This has to do with separated lanes. If there is a guardrail or other separation between the lanes it may be wise to separate them in Waze. Do this in consultation with your mentor. <br>
_I do not know why there is no direction indicator attached._

**3. Some hmp's are missing?** <br>
All hmp's were obtained from the Rijkswaterstaat database. Not all roads start with 0. The [website of Stichting IMN](http://www.stichtingimn.nl/imkaart/) has a map with all hmp's. This is a little out of date, but can be used as a reference.

**4. I get this** `Property streetID of Venue with ID -104 references Street with no generated ID for -100` **error.**
Unfortunately, I have no idea how this error can be remedied. Try to store fewer hmp's at the same time. Sometimes it only works by storing (a part) one by one. If someone has another solution, please let me know.
Check street and city `none` should help. 