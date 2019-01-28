# Our folder pattern



Vi skal bruke en litt modifisert Component Folder Pattern. 
vi har et components/ directory hvor alle komponentene ligger. 
Hver komponent ligger som en mappe inni der. Alle ting som skal til for å bygge opp den komponenten skal ligge i mappen. Altså presentational, container, actions and reducers. Og alt av subkomponenter.
Først og fremst, hvis vi har “subkomponenter” som ikke skal kunne brukes utenom konteksten til parentkomponenten så lever den bare inni parentkomponenten sin mappe. No problemo
Da kan de forsåvidt ha en mappe inni der også hvis de trenger mer en en fil
Hvis vi har subkomponenter som også er “fullverdige komponenter” altså at de er en komplett greie, så får de en egen mappe på samme måte som parenten gjør, også kan man bare referere til den
Også hvis vi har subkomponenter som ikke gir noen mening uten konteksten til en parent, men som brukes i flere parents, så kan vi ha en parts/ hvor de kan leve

