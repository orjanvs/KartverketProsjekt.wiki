# Unittesting scenarier

Testene ligger i egen test solution kalt KartverketProsjekt.UnitTests. 
* Strukturen baserer seg på en test-klasse for hver Controller.
* For dette prosjektet er det bare blitt laget fem unittester for MapReportController for å vise konseptet rundt unittesting.

**AddForm_ShouldReturnView_WhenModelStateIsInvalid()**
* Tester om AddForm()-metoden returnerer til AddForm-viewet i sin originale stand hvis tilstanden på modellen er ugyldig. 
    - Arrange: 

**AddForm_UnauthenticatedUser_RedirectsToLoginView()**

**AddForm_ShouldRedirectToViewReport_WhenModelStateIsValidAndUserIsFound()**

**DeleteMapReport_RedirectsToListForm_When_MapReportId_IsValid()**

**DeleteMapReport_ReturnsNotFoundResult_When_MapReportId_IsNotValid()**


