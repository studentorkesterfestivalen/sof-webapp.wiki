För att hantera FAQs på ett smidigare sätt än att köra det direkt i html-kod som gör att om man vill ändra något så måste man köra en pull request så har ett API-skrivts för det.

## sof-dbapp ##

API finns här. Det har som väldigt standard vissa funktioner i sin controller. Dessa är

+ Create
+ Show
+ Update
+ Destroy

Det finns även två olika faq-controllers, en för faq-group och en för faq. Detta då en faq ska tillhöra en grupp och när man kollar på den på hemsidan så ska de faq:en ligga under en rubrik, tex. biljettförsäljning. De har båda samma funktionallitet i stortsätt.


## sof-webapp ##

Agerar gränssnitt till API:et som sof-dbapp hanterar. Här kan man skapa faq-groups och faqs, samt ändra i dom.

