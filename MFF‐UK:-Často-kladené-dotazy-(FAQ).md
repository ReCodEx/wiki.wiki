Tato stránka obsahuje často kladené dotazy posbírané na MFF UK. Obecné FAQ naleznete [zde](https://github.com/ReCodEx/wiki/wiki/FAQ).
Otázky jsou pro přehlednost rozděleny do několika kategorií.

Pokud zde nenajdete odpovědi, zkuste se prosím podívat do [uživatelské dokumentace](https://github.com/ReCodEx/wiki/wiki/User-documentation).

## Všichni uživatelé

> **Jak si založím účet?**

Účet je studentům a zaměstnancům MFF (a vybraných dalších fakult) založen automaticky při prvním přihlášení přes CAS (*Přihlásit se pomocí externí služby*).

> **Autentizace CASem se podaří, ale účet se mi nevytvoří, co s tím?**

Problém je nejspíš ve vašich parametrech v CUNI LDAPu. Účty se vytvářejí jen běžným studentům a vyučujícím. Pokud jste jiným typem studenta (externista, CŽV, ...) nebo vyučujícího, postupujte následovně:
1. Pokud jste běžným studentem na MFF, ověřte, že tomu tak je i ve vašich záznamech (např. nemáte přerušené studium). Pokud je problém zde, pokuste se o nápravu přes studijní oddělení.
2. Kontaktujte svého vyučujícího u předmětu, který chcete studovat, a předejte mu kontaktní údaje (uveďte stejnou e‑mailovou adresu jako máte v SISu). Vyučující vám pošle pozvánku, na základě které si vytvoříte lokální účet.
3. Pokud předchozí pravidlo nelze použít, obraťte se na podporu (`recodex@mff.cuni.cz`).

Po vytvoření lokálního účtu je možné se přihlašovat i CASem (účty se automaticky spárují). Podmínkou je, aby lokální účet měl stejnou e‑mailovou adresu, jako máte v CASu.

> **Můžu dostat i lokální účet?**

Ano, a je to dobrý nápad. Pak se můžete přihlásit, i když nefunguje CAS. Po přihlášení (přes CAS) hledejte na stránce *Nastavení* tlačítko *Vytvořit lokální účet*.

> **Co když zapomenu heslo k lokálnímu účtu?**

Klikněte na odkaz pod přihlašovacím formulářem (*Obnovit své heslo*). Po zadání své e‑mailové adresy vám bude zaslán odkaz pro jednorázovou změnu hesla.

> **ReCodEx mi při přihlášení píše, že můj účet je zablokovaný!**

Účty v ReCodExu po několika letech odstraňujeme; před samotným odstraněním je nejprve zablokujeme. Pokud jste se několik let nepřihlásili, je to nejspíše tento případ. Kontaktujte podporu (`recodex@mff.cuni.cz`) a požádejte o odblokování účtu.


## Studenti

V první řadě bychom vás rádi požádali, abyste své problémy, se kterými si neporadíte sami (ani po přečtení tohoto textu), řešili nejprve se svým vyučujícím. Podporu kontaktujte až v případě, že vyučující nemůže daný problém vyřešit, případně nemáte jinou možnost. Děkujeme :)

> **Proč po prvním přihlášení nevidím žádné skupiny?**

Pokud váš předmět neuvádí jinak, přihlašování do skupin řeší modul *SIS integrace*. V něm uvidíte seznam vašich rozvrhových lístků a k nim navázaných skupin ReCodExu, do kterých se následně můžete přihlásit.

> **Proč v SIS integraci u svého lístku nevidím žádné (resp. ty správné) skupiny?**

Skupiny vytvářejí vyučující pro své předměty, obraťte se na něj. Je možné, že skupiny ještě nestihl vytvořit, případně používá jiný mechanismus přidávání studentů do skupiny (např. vám poslal pozvánku).

> **Můžu se odhlásit ze skupiny?**

Záleží na konfiguraci skupiny. Pokud nevidíte tlačítko pro odhlášení ze skupiny, pak to vyučující v dané skupině studentům neumožňuje. Pokud máte legitimní důvod (např. změna cvičení), požádejte svého vyučujícího, aby vás ze skupiny odebral.

> **Proč máme jen X (obvykle 50) pokusů na odevzdání řešení? To není dost k odladění úlohy...**

ReCodEx je nástroj k odevzdávání (odladěných) řešení, ne pro online debugging. Počty odevzdání mají limit, aby nemohlo dojít k přehlcení systémů. Také to má motivovat k tomu, abyste si svá řešení otestovali (nebo alespoň zkusili zkompilovat), než je odevzdáte. Pokud vám pokusy dojdou, vyučující může stará (špatná) řešení smazat a tím vám přidat pokusy.

> **Odevzdal jsem řešení, ale místo výsledků vidím, že řešení _selhalo_. Co dělám špatně?**

Selhání ve vyhodnocení může mít několik důvodů, ty nejčastější jsou:
- Odevzdáváte jiné soubory, než máte. Ve zprávě se objeví hláška `File xxx is already defined by author of the exercise`, která indikuje soubor, který jste neměli odevzdat. Přečtěte si znovu zadání!
- Chyba v nastavení úlohy. Neodevzdávejte znovu, ale kontaktujte vašeho vyučujícího.
- Chyba backendu ReCodExu. Systém má kontinuální monitoring, takže je také možné, že na opravě problému se již pracuje. V každém případě **neodevzdávejte** řešení znovu, ale kontaktujte vašeho vyučujícího, případně vyčkejte na opravu.

Pokud je chyba v úloze nebo samotném systému, dojde po opravě k novému vyhodnocení vaší již odevzdané úlohy, takže není třeba odevzdávat znovu.


## Vyučující

> **Jak funguje organizace skupin v ReCodExu?**

Většina předmětů používá tříúrovňovou hierarchii Skupina předmětu > Semestr > Cvičení (odpovídá rozvrhovému lístku). Skupiny cvičení jsou běžné skupiny (kam se přihlašují studenti a kde se zadávají úlohy), ostatní úrovně jsou organizační (studenti se tam nemůžou přihlásit). Skupiny předmětů (nejvyšší úroveň) slouží typicky také jako složka pro úlohy (ze kterých se vytvářejí *zadané úlohy* ve skupinách cvičení). Skupina semestru se (společně s celým podstromem) po skončení semestru (resp. akademického roku) přesune do archivu.

> **Začal semestr, ale stále nemám žádné skupiny pro cvičení, proč?**

Skupiny pro jednotlivá cvičení vytvoříte v modulu *SIS integrace*, kde se vám nabídne seznam předmětů (rozvrhových lístků), které vyučujete. Buď můžete vytvořit novou skupinu v podstromě pod příslušným semestrem a předmětem, nebo můžete svázat rozvrhový lístek s již existující skupinou, kterou administrujete. Pokud ještě nemáte odpovídající skupiny pro předmět/semestr, kontaktujte podporu (`recodex@mff.cuni.cz`).

> **Proč nevidím v nově vytvořené skupině žádné studenty?**

Automatické načtení zapsaných studentů nám SIS neumožňuje. Studenti se mohou do vytvořených skupin hlásit také v modulu *SIS integrace* (kde vidí skupiny odpovídající jejich rozvrhovým lístkům).

> **Můžu přidat studenty i jinak?**

Studenty lze přidávat ručně jednoho po druhém (*Studenti ve skupině*, formulář *Přidat studenta*). Na stejném místě je možné *Pozvat k registraci* studenta, který ještě nemá účet v ReCodExu (pokud má účet v CAS/LDAP, je nezbytné vyplnit mu stejnou emailovou adresu, aby mohly být účty později spárovány). Alternativní postup je vytvořit *Pozvánku* (odkaz), kterou lze studentům zaslat alternativními kanály (email, Mattermost, ...).

> **Jaký je rozdíl mezi administrátorem a vedoucím skupiny?**

Administrátor má všechna práva na danou skupinu i podskupiny. Vedoucí nemůže manipulovat s vyučujícími ve skupině a toto právo se nedědí na podskupiny, jinak má stejná práva jako administrátor (může spravovat studenty, zadávat úkoly...). Vedoucí se také nezobrazuje v seznamu administrátorů (ve stromových zobrazeních skupin).

> **Kdo je to pozorovatel skupiny?**

Jedná se o roli uživatele ve skupině (jako je administrátor nebo vyučující). Pozorovatel vidí všechny informace skupiny, ale pouze v režimu pro čtení.

> **Ze skupiny mi zmizel student, kam se poděl?**

Ve výchozím nastavení se mohou studenti sami odhlásit ze skupiny (bez vědomí vyučujícího). Pokud je toto nežádoucí, upravte nastavení skupiny a zaškrtněte příznak *Zadržuje studenty*. U takové skupiny pak může odhlásit studenty pouze vyučující (administrátor/vedoucí). Studenta také můžete do skupiny snadno vrátit (a znovu uvidíte jeho odevzdná řešení a body, tyto údaje se při opuštění skupiny nemažou).

> **Co je to zkoušková skupina?**

Jedná se pouze o příznak, který indikuje, že skupina slouží k jednorázovému testu/zkoušce (u skupiny se bude zobrazovat příslušná ikonka). Tento příznak je nezávislý na nastavení [zkouškových termínů](https://github.com/ReCodEx/wiki/wiki/User-documentation%3A-Exam-groups), které lze plánovat i v normální skupině.

> **Omylem jsem si smazal skupinu/úlohu. Jde to zachránit?**

Není důvod k panice. Klíčové entity (skupiny, úlohy, zadané úlohy, ...) se nikdy přímo nemažou, ale pouze se v databázi označí jako smazané. Operaci je tedy možné vrátit zpět, ale vyžaduje to zásah administrátora systému. Pokud taková situace nastane, obraťte se co nejdříve na podporu (`recodex@mff.cuni.cz`) a poskytněte co nejvíce informací (co a kde jste smazali, kdy přibližně k tomu došlo, ...).

> **Často řeším hromadné operace v ReCodExu. Jak se neuklikat k smrti?**

ReCodEx má klasické REST API, které je [zdokumentované](https://recodex.github.io/api/). Vedle toho nabízíme [knohovnu pro Python](https://github.com/ReCodEx/pylib) a její nadstavbu pro příkazovou řádku [CLI](https://github.com/ReCodEx/cli). S jejich pomocí můžete řadu operací automatizovat skripty v Pythonu nebo Bashi. Pro ladění je vhodné si skripty zkoušet na naší [testovací instanci ReCodExu](https://recodex-test.ms.mff.cuni.cz/), kam se každou noc překopírují data z ostrého prostředí.