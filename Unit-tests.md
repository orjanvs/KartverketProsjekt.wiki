# Unittesting scenarier

Testene ligger i egen test solution kalt KartverketProsjekt.UnitTests. 
* Strukturen baserer seg på en test-klasse for hver Controller.
* For dette prosjektet er det bare blitt laget fem unittester for MapReportController for å vise konseptet rundt unittesting.

**AddForm_ShouldReturnView_WhenModelStateIsInvalid()**
* Tester om AddForm()-metoden returnerer til View() hvis tilstanden på modellen er ugyldig. 
     - Arrange: Simulerer en feiltilstand i modellen og oppretter en ny instans av viewmodellen AddMapReportRequest().
     - Act: Kaller AddForm()-metoden i controlleren med viewmodel instansen som parameter.
     - Assert: Bruker Assert.IsType<ViewResult> for å sjekke at det metoden returnerer er av typen ViewResult, og etterpå verifiserer den om at repositorymetoden aldri ble kalt. 

**AddForm_UnauthenticatedUser_RedirectsToLoginView()**
     - Arrange: 
     - Act:
     - Assert:

**AddForm_ShouldRedirectToViewReport_WhenModelStateIsValidAndUserIsFound()**
     - Arrange: 
     - Act:
     - Assert:

**DeleteMapReport_RedirectsToListForm_When_MapReportId_IsValid()**
     - Arrange: 
     - Act:
     - Assert:

**DeleteMapReport_ReturnsNotFoundResult_When_MapReportId_IsNotValid()**
     - Arrange: 
     - Act:
     - Assert:


