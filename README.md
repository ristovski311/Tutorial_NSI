## Tutorial - Napredno Softversko Inženjerstvo

> Projekat za potrebe predmeta Napredno Softversko Inženjerstvo na Master studijama Elektronskog fakulteta u Nišu. 

![Ilustracija LLM-a][ilustracijaUvodna]

# Sadržaj

- [Sadržaj](#sadržaj)
- [Uvod](#uvod)
- [Osnovni pojmovi](#osnovni-pojmovi)
  - [Veliki jezički model](#veliki-jezički-model)
  - [Tokeni i tokenizacija](#tokeni-i-tokenizacija)
  - [Embeddings](#embeddings)
  - [Pažnja](#pažnja)
  - [Kontekstni prozor](#kontekstni-prozor)
  - [Temperatura i uzorkovanje](#temperatura-i-uzorkovanje)
  - [Halucinacije i nedeterminizam](#halucinacije-i-nedeterminizam)
  - [Prompt i prompt inženjering](#prompt-i-prompt-inženjering)
- [Preduslovi i troškovi](#preduslovi-i-troškovi)
- [Praktični rad](#praktični-rad)
- [Ograničenja](#ograničenja)
- [Upotreba AI-ja](#upotreba-ai-ja)
- [Zaključak](#zaključak)
- [Reference](#reference)


# Uvod
Cilj ovog rada jeste predstavljanje osnovnih pojmova, termina i koncepata koje svaki korisnik AI alata treba da zna. Prilikom korišćenja različitih AI alata, susrećemo se sa mnogim terminima – token, prompt, halucinacije itd. Često prelazimo preko značenja ovih pojmova i slepo koristimo ono što nam alat pruža, bez da se zapitamo kako i zašto on nešto radi, kreira, generiše... Zato se može dogoditi da nismo zadovoljni rezultatom koji dobijemo od velikog jezičkog modela, a da zapravo i ne razumemo zašto je on loš, da li je problem u alatu ili u načinu na koji smo mi predstavili problem za koji tražimo rešenje.  

Poznavanje pojmova kao što su prompt, token, uzorkovanje, temperatura, kontekstni prozor i slično nam pomaže da razumemo jezik velikog jezičkog modela i kako on u pozadini radi. Na taj način povećavamo šanse da od njega dobijemo ono što nam je zapravo potrebno, time što ćemo promeniti način na koji predstavljamo naš problem. Oblikovanjem komunikacije sa modelom u skladu sa načinom njegovog internog rada nam obezbeđuje kvalitetniju interakciju sa njim kao i kvalitetnije i primerenije odgovore na naša pitanja.  

U prvom delu rada prikazani su upravo najznačajniji pojmovi i koncepti koje korisnici treba da znaju. Opisani su tokeni i proces tokenizacije, promptovi, proces embedding-a, temperatura i uzorkovanje, pažnja, kontekstni prozori, zatim halucinacije i nedeterminizam koji uzrokuje mogućnost da za isti prompt dobijamo različite odgovore, i na kraju proces prompt inženjeringa.  

Kroz praktične primere predstavljene korišćenjem modela qwen2.5-coder:1.5b dodatno ćemo se upoznati sa prethodno opisanim konceptima. Biće prikazano poređenje procesa tokenizacije za različite jezike, kao i primeri haluciniranja modela sa načinima otkrivanja ovakvih pojava. Takođe, biće prikazan i uticaj temperature na dobijeni odgovor kroz više uzastopnih zahteva za generisanjem iste funkcije. Dati su i preduslovi i procenjeni troškovi za korišćenje datog modela kao i njegova ograničenja.  

Na kraju, navedeni su načini na koje je AI korišćen za potrebe realizacije ovog projekta, i šta smo na osnovu svega mogli da zaključimo. 

# Osnovni pojmovi

Korišćenjem LLM-ova susrećemo se sa različitim pojmovima i konceptima kao što su token, halucinacija, prompt ili kontekst. Za neke od njih možemo intuitivno pretpostaviti šta znače dok su nam ostali potpuna misterija. U ovom delu biće opisano šta zapravo predstavljaju neki od najznačajnijih pojmova i termina koji se vezuju za LLM-ove. To su:
1. Veliki Jezički Model (LLM)
2. Tokeni i tokenizacija
3. Embeddings
4. Pažnja
5. Kontekstni prozor
6. Temperatura i uzorkovanje
7. Halucinacije i nedeterminizam
8. Prompt i prompt inženjering

## Veliki jezički model
Kako navodi [[1]][ibm], veliki jezički model (eng. Large Language Model - u nastavku LLM) predstavlja kategoriju modela dubokog učenja, treniranog nad ogromnom količinom podataka, tako da mogu da razumeju i generišu prirodni jezik i druge vrste sadržaja kao i da ispunjavaju različite vrste zadataka. LLM-ovi su izgrađeni nad specifičnom arhitekturom neuronskih mreža poznatom kao transformer, koja je odlična kada je u pitanju razumevanje teksta i određivanje paterna u istom.  
Često se upotrebljavaju termini AI i LLM kao da su u pitanju sinonimi. Ipak, to nije slučaj, i važno je napomenuti hijerarhiju koja je prisutna, a koja je prikazana na slici 2.1a. LLM je podskup oblasti dubokog učenja, koji je podskup oblasti mašinskog učenja, a koja sama predstavlja jednu od grana veštačke inteligencije.

![Odnos AI i LLM][ilustracijaLLM]

Kako zapravo radi LLM:  
Tokom treniranja nad velikim skupovima tekstualnih i kodnih podataka, LLM uči statističke obrasce, sintaksu i semantičke veze u jeziku. Kada korisnik pošalje upit (prompt), ulaz se najpre razlaže na tokene i mapira u numeričke reprezentacije, nakon čega transformer arhitektura kroz mehanizam pažnje (attention) sagledava kontekst i odnose između tokena. Na izlazu model formira raspodelu verovatnoća za naredni token, a postupkom uzorkovanja (sampling) bira jedan token, dodaje ga na dosadašnji niz i proces ponavlja korak po korak dok se ne formira ceo odgovor. Ovakav način rada čini LLM izuzetno dobrim za prepoznavanje obrazaca i generisanje smislenog teksta ili koda, ali istovremeno znači da on predviđa verovatne nastavke na osnovu naučenih obrazaca, a ne proverava činjenice ili izvršava kod kao kompajler.

## Tokeni i tokenizacija
> TODO
## Embeddings
> TODO
## Pažnja
> TODO
## Kontekstni prozor
> TODO
## Temperatura i uzorkovanje
> TODO
## Halucinacije i nedeterminizam
> TODO
## Prompt i prompt inženjering
> TODO

# Preduslovi i troškovi
> TODO
# Praktični rad
> TODO
# Ograničenja
> TODO
# Upotreba AI-ja
> TODO
# Zaključak
> TODO
# Reference
[ilustracijaUvodna]: https://github.com/ristovski311/Tutorial_NSI/blob/main/ilustracije/ilustracijaUvodna.png
[ilustracijaLLM]: https://github.com/ristovski311/Tutorial_NSI/blob/main/ilustracije/LLM.png
[ibm]:  https://www.ibm.com/think/topics/large-language-models