Tato stránka obsahuje často kladené dotazy posbírané na MFF-UK. Obecný FAQ můžete nalézt [zde](https://github.com/ReCodEx/wiki/wiki/FAQ).
Otázky jsou pro přehlednost rozděleny do několika kategorií.

Pokud nenaleznete odpovědi zde, zkuste se prosím podívat do [uživatelské dokumentace](https://github.com/ReCodEx/wiki/wiki/User-documentation).

## Všichni uživatelé

> **Jak si založím účet?**

Účet je studentům a zaměstnancům MFF (a vybraných dalších fakult) založen automaticky při prvním přihlášení pře CAS (*Přihlásit se pomocí externí služby*). 

> **Autentizace CAS-em se podaří, ale účet se mi nevytvoří, co s tím?**

Problém je nejspíš ve vašich parametrech v CUNI LDAPu. Účty se vytváří jen běžným studentům a vyučujícím. Pokud jste jiným typem studenta (externista, CŽV, ...) nebo vyučujícího, postupujte následovně:
1. Pokud jste běžným studentem na MFF, ověřte, že tomu tak je (např. nemáte přerušené studium). Pokud je problém zde, pokuste se o nápravu přes studijní oddělení.
2. Kontaktujte vašeho vyučujícího u předmětu, který chcete studovat, a předejte mu kontaktní údaje (uveďte stejnou emailovou adresu, jako máte v SISu. Vyučující vám pošle pozvánku, na základě které si vytvoříte lokální účet.
3. Pokud předchozí pravidlo nelze použít, obraťte se na podporu (`recodex@mff.cuni.cz`).

Po vytvoření lokálního účtu je možné se přihlašovat i CASem (účty se automaticky spárují). Podmínkou je, aby lokální účet měl stejný email, jaký máte v CASu.

> **Můžu dostat i lokální účet?**

Ano a je to dobrý nápad. Pak se můžete přihlásit, i když nefunguje CAS. Po přihlášení (přes CAS) hledejte na stránce *Nastavení* tlačítko *Vytvořit lokální účet*.

> **Co když zapomenu heslo k lokálnímu účtu?**

Klikněte na odkaz pod přihlašovacím formulářem (*Obnovit své heslo*). Po zadání vaší emailové adresy vám bude zaslán link pro jednorázovou změnu hesla.

> **ReCodEx mi při přihlášení píše, že můj účet je zablokovaný!**

Účty v ReCodExu po několika letech odstraňujeme a před-krokem k odstranění je nejprve zablokování účtu. Pokud jste se několik let nepřihlásili, je to nejspíše tento připad. Kontaktujte podporu (`recodex@mff.cuni.cz`) a požádejte o povolení účtu.


## Studenti

V první řadě bychom Vás rádi požádali, abyste vaše problémy, se kterými si neporadíte sami (ani po přečtení tohoto textu), řešili nejprve s vašim vyučujícím. Podporu kontaktujte až v případě, že vyučující nemůže daný problém vyřešit, případně nemáte jinou možnost. Děkujeme :)

> **Proč po prvním přihlášení nevidím žádné skupiny?**

Pokud váš předmět neuvádí jinak, přihlašování do skupin řeší modul *SIS Integrace*. V něm uvidíte seznam vašich rozvrhových listků a k nim navázaných ReCodEx skupin, do kterých se následně můžete přihlásit.

> **Proč v SIS integrace u svého lísku nevidím žádné (resp. ty správné) skupiny?**

Skupiny vytváří vyučující pro své předměty, obraťte se na něj. Je možné, že skupiny ještě nestihl vytvořit, případně používá jiný mechanismus přidávání studentů do skupiny (např. vám poslal pozvánku).

> **Můžu se odhlásit ze skupiny?**

Záleží na konfiguraci skupiny. Pokud nevidíte tlačitko pro odhlášení ze skupiny, pak to vyučující v dané skupině studentům neumožňuje. Pokud máte legitimní důvod (např. změna cvičení), požádejte vašeho vyučujícícho, aby vás ze skupiny odebral.

> **Proč máme jen X (obvykle 50) pokusů na odevzdání řešení? To není dost k odladění úlohy...**

ReCodEx je nástroj k odevzdávání (odladěných) řešení, ne pro online debugging. Počty odevdání mají limit, aby nemohlo dojít k přehlcení systémů. Také to má motivovat k tomu, abyste si svá řešení otestovali (nebo alespoň zkusili zkompilovat), než je odevzdáte. Pokud vám řešení dojdou, vyučující může stará (špatná) řešení smazat a tím vám přidat pokusy.

> **Odevzdal jsem řešení, ale misto výsledků vidím, že řešení _selhalo_. Co dělám špatně?**

Selhání ve vyhodncení může mít několik důvodů, ty nejčastější jsou:
- Odevzdáváte jíné soubory, než máte. Ve zprávě se objeví hláška `File xxx is already defined by author of the exercise`, která indikuje soubor, který jste neměli odevzdat. Přečtěte si znovu zadání!
- Chyba v nastavení úlohy. Neodevzdávejte znovu, ale kontaktujte vašeho vyučujícího.
- Chyba backendu ReCodExu. Systém má kontinuální monitoring, takže je také možné, že na opravě problému se již pracuje. V každém příadě **neodevzdávejte** řešení znovu, ale kontaktujte vašeho vyučujícího, případně vyčkejte na opravu.

Pokud je chyba v úloze nebo samotném systému, dojde po opravě k novému vyhodnocení vaší již odevzdané úlohy, takže není třeba odevzdávat znovu.


## Vyučující

> **Jak funguje organizace skupin v ReCodExu?**

Většina předmětů používá 3-úrovňovou hierarchii Skupina předmětu(ů) > Semestr > Cvičení (odpovídá rozvrhovému lístku). Skupiny cvičení jsou běžné skupiny (kam se přihlašují studenti a kde se zadávají úlohy), ostatní úrovně jsou organizační (studenti se tam nemůžou přihlásit). Skupiny předmětů (nejvyšší úroveň) slouží typicky také jako složka pro úlohy (ze kterých se se vytváří *zadané úlohy* ve skupinách cvičení). Skupina semestru se (společně s celým podstromem) po skončení semestru (resp. akademického roku) přesune do archivu.

> **Začal semestr, ale stále nemám žádne skupiny pro cvičení, proč?**

Skupiny pro jednotlivá cvičení vytvoříte v modulu *SIS integrace*, kde se vám nabídne seznam předmětů (rozvrhových lístků), které vyučujete. Buď můžete vyrobit novou skupinu v podstromě pod příslušným semestrem a předmětem, nebo můžete svázat rozvrhový lístek s již existující skupinou, kterou administrujete. Pokud ještě nemáte odpovídající skupiny pro předmět/semestr, kontaktujte podporu (`recodex@mff.cuni.cz`).

> **Proč nevidím v nově vyrobené skupině žádné studenty?**

Automatické načtení zapsaných studentů nám SIS neumožňuje. Studenti se můžou do vytvořených skupin hlásit také v modulu *SIS integrace* (kde vidí skupiny opodvídající jejich rozvrhovým lístkům).

> **Jaký je rozdíl mezi administrátorem a vedoucím skupiny?**

Administrátor má všechna práva na danou skupinu i podskupiny. Vedoucí nemůže manipulovat s vyučujícími ve skupině a toto právo se nedědí na podskupiny, jinak má stejná práva jako administrátor (může spravovat studenty, zadávat úkoly...). Vedoucí se také nezobrazuje v seznamu administrátorů (ve stromových zobrazeních skupin).

> **Kdo je to pozorovatel skupiny?**

Jedná se o roli uživatele ve skupine (jako je administrátor nebo vyučující). Pozorovatel vidí všechny informace skupiny, ale pouze v režimu pro čtení.

> **Ze skupiny mi zmizel student, kam se poděl?**

Ve výchozím nastavení se můžou studenti sami odhlásit ze skupiny (bez vědomí vyučujícího). Pokud je toto nežádoucí, upravte nastavení skupiny a zaškrtněte příznak *Zadržuje studenty*. U takové skupiny pak může odhlásit studenty pouze vyučující (administrátor/vedoucí).

> **Co je to zkoušková skupina?**

Jedná se pouze o příznak, který indikuje, že skupina slouží k jednorázovému testu/zkoušce (u skupiny se bude zobrazovat příslušná ikonka). Tento příznak je nezávíslý na nastavení [zkouškových termínů](https://github.com/ReCodEx/wiki/wiki/User-documentation%3A-Exam-groups), které lze plánovat i v normální skupině.
