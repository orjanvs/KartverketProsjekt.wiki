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

**AddForm_ShouldRedirectToViewReport_WhenModelStateIsValidAndUserIsFoundAndAttachmentIsAdded()**
* Tester at metoden sender brukeren til ViewReport-siden ved en gyldig innsending av en autorisert bruker og at vedlegg legges til og blir korrekt håndtert. 
     - Arrange: Lager en mock av et IFormFile objekt for å simulere en filopplasting. Oppretter en gyldig instans av viewmodellen. Lager en mock av en MapReport av typen MapReportModel med id = 1, denne simulerer innmeldingen som blir lagt til repositoryen. Lager en mock av newMapReport av typen MapReportModel for å sende inn som parameter til HandleAttachment()-metoden. Setter mocken av MapReportRepository til å returnere den mockede MapReporten når AddMapReportAsync() kalles. 
     - Act: Kaller AddForm()-metoden med viewmodell-instansen som parameter. 
     - Assert: Sjekker at resultatet er av typen RedirectToActionResult og at actionnavn er lik "ViewReport". Sjekker også at RouteValue er lik id til mockMapReport. Verifiserer at AddMapReportAsync og GetUserAsync metodene ble kun kalt en gang hver. Bruker refleksjon for å få HandleAttachment()-metoden fra controlleren og verifisere at den eksisterer. Kjører HandleAttachment()-metoden med request og newMapReport objekter og sjekker at det er Attachments property ikke er null, at det er nøyaktig ett vedlegg og at filnavnet på vedlegget er lik "test.jpg".

**DeleteMapReport_RedirectsToListForm_When_MapReportId_IsValid()**
* Sjekker at DeleteMapReport()-metoden sender brukeren til ListForm-siden hvis MapReportId er gyldig
     - Arrange: Setter opp mocken av MapReportRepository til å returnere true om metoden kalles med hvilken som helst int verdi.
     - Act: Kaller DeleteMapReport()-metoden med 1 som parameter. 
     - Assert: Sjekker at resultatet er av typen RedirectToActionResult og at actionnavnet er lik "ListForm". 

**DeleteMapReport_ReturnsNotFoundResult_When_MapReportId_IsNotValid()**
* Sjekker at DeleteMapReport()-metoden returner NotFoundResult hvis MapReportId er ikke gyldig. 
     - Arrange: Setter opp mocken av MapReportRepository til å returnere false om metoden kalles med hvilken som helst int verdi.
     - Act: Kaller DeleteMapReport()-metoden med 1 som parameter.
     - Assert: Sjekker at resultatet er av NotFoundObjectResult og at det er lik "Map report with ID 1 was not found or could not be deleted."


