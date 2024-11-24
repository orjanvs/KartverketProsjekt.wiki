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
* Tester om AddForm()-metoden sender brukere uten autorisert tilgang til login-siden.
     - Arrange: UserManager-mocken settes opp til å returnere null når den kalles med hvilket som helst ClaimPrincipal. En instans av viewmodellen settes også opp med nødvendig testdata for at ModelState skal være valid. 
     - Act: Kaller AddForm()-metoden med viewmodell-instansen som parameter. 
     - Assert: Sjekker at metoden returnerer noe av typen RedirectToActionResult, og sjekker at resultatet for Actionnavn er lik "Login" og Controllernavn er lik "Account". 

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


