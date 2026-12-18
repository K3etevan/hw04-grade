# hw04-grade

JavaScript-ის პროგრამა, რომელიც 0-დან 100-მდე ქულას აფასებს (`if / else if / else`), ამოწმებს ჩაბარების სტატუსს (`ternary`) და ბეჭდავს მოკლე შეტყობინებას (`switch`).

## ტერმინალში დაბეჭდილი შედეგები

```text
Score: 0 | Grade: F | Status: not passed | Message: სამწუხაროდ, ვერ ჩააბარე.
Score: 50 | Grade: F | Status: not passed | Message: სამწუხაროდ, ვერ ჩააბარე.
Score: 51 | Grade: E | Status: passed | Message: გამსვლელი ქულაა.
Score: 91 | Grade: A | Status: passed | Message: შესანიშნავი შედეგია!
Score: 100 | Grade: A | Status: passed | Message: შესანიშნავი შედეგია!
```

## სატესტო ცხრილი

| ქულა | მოსალოდნელი შეფასება | რა დაბეჭდა პროგრამამ |
| :---: | :---: | :--- |
| 0 | F | `Score: 0 \| Grade: F \| Status: not passed \| Message: სამწუხაროდ, ვერ ჩააბარე.` |
| 50 | F | `Score: 50 \| Grade: F \| Status: not passed \| Message: სამწუხაროდ, ვერ ჩააბარე.` |
| 51 | E | `Score: 51 \| Grade: E \| Status: passed \| Message: გამსვლელი ქულაა.` |
| 91 | A | `Score: 91 \| Grade: A \| Status: passed \| Message: შესანიშნავი შედეგია!` |
| 100 | A | `Score: 100 \| Grade: A \| Status: passed \| Message: შესანიშნავი შედეგია!` |
