**TEST CASE ID:** ??

**Title:** A Guest User Searches for a Topic and Finds it.

**Related Requirements:** 2.9

**Preconditions:** Topic with name "Jennifer Lopez" which has been searched 10 times before by any user, topic with name "Jennifer Lawrence" searched 15 times before by any user, topic with name "Jennifer Aniston" searched 14 times before by any user exist in topic database.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) Guest user finds Search Bar on the current page.||||||
|2) Guest user types keyword.|keyword "Jennifer"|Autocomplete offers "Jennifer Lawrence". Below the Search Bar, a search results screen pops up. "Jennifer Lawrence", "Jennifer Aniston" and "Jennifer Lopez are listed respectively on search results screen."||||
|3) Guest user chooses "Jennifer Lopez" from the search results screen.||In the search bar, "Jennifer Lopez" appears.||||
|4) Guest user clicks Search button.||A topic page associated with "Jennifer Lopez" will be loaded.||||


**TEST CASE ID:** ??

**Title:** A Guest User Searches for a Topic and Fails to Find it.

**Related Requirements:** 2.9

**Preconditions:** Topic with name "Jennifer Lopez" which has been searched 10 times before by any user, topic with name "Jennifer Lawrence" searched 15 times before by any user, topic with name "Jennifer Aniston" searched 14 times before by any user exist in topic database.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) Guest user finds Search Bar on the current page.||||||
|2) Guest user types keyword.|keyword "Jennifer"|Autocomplete offers "Jennifer Lawrence". Below the Search Bar, a search results screen pops up. "Jennifer Lawrence", "Jennifer Aniston" and "Jennifer Lopez are listed respectively on search results screen."||||
|3) Guest user goes on typing keyword.|keyword "Jennifer Lee"|Autocomplete does not offer anything. Search results screen is empty. In the search bar, "Jennifer Lee" appears.||||
|4) Guest user clicks Search button.||A page that contains a text "no such a result" will be loaded. This page will contain a HomePage button.||||