# Syntaxe a konstrukty jazyka
## Identifikátory
Identifikátory v jazyce L2 slouží pro pojmenování L-skriptů, L-systémů, parametrů předchůdců přepisovacích pravidel, proměnných a funkcí. Názvy jsou citlivé na velká a malá písmena. 
Pro identifikátory dále platí následující pravidla:
	prvním znakem může být pouze písmeno nebo podtržítko (_);
	pro identifikátory proměnných platí, že první písmeno může být pouze znak dolaru ($);
	ostatní znaky se mohou skládat z písmen, číslic nebo podtržítka.
Příklad Příklad 4.2 zobrazuje přepisy různých validních identifikátorů, z nichž první tři jsou identifikátory proměnných.
	
$_promenna1, $PROMENNA1, $promena1, Identifikator, identiFikator, Iden_tifikator_2 

## Komentáře
Jazyk L2 podporuje řádkové komentáře. Všechny znaky za symbolem // jsou až do konce řádku ignorovány. Viz příklad Příklad 4.3.

		
// Tento text je komentář


## Klíčová slova
Tabulka Tabulka 3.2 zobrazuje seznam klíčových slov, která nesmí být využívány jako identifikátory.
Tabulka 3.2 – Klíčová slova
lscript	lsystem	alphabet
using	sublsystem	call
main	derive	include

## Datové typy
Jazyk L2 podporuje pouze jediný datový typ. Do proměnných a argumentů symbolů lze předávat pouze číselné hodnoty s plovoucí řádovou čárkou. 
Příkazy
V jazyce L2 se veškeré příkazy musí oddělovat středníkem. Z příkladu Příklad 4.4 vyplývá, že jako příkaz je brána i deklarace L-systému. Stejné pravidlo platí pro deklarace L-skriptu nebo abecedy.

    lsystem MyLSystem(A(1), 3) using Turtle2D {
        $a=3;
        // tělo L-systému
    };
    main call MyLSystem();
  
## Operátory a výrazy
Prvním operátorem v jazyce L2 je operátor přiřazení. Má podobu rovnítka (=) a přiřazuje hodnotu na pravé straně do proměnné na pravé straně.
Dále pak L2 podporuje operátory pro matematické výrazy: 
	Operátory aditivní (+, -) pro součet a rozdíl, 
	operátory multiplikativní (*, /) pro součin a dělení.
Výrazy stejně jako v jiných programovacích jazycích slouží pro určení vztahu pro výpočet hodnoty. V jazyce L2 lze ve výrazech používat matematické operátory, proměnné a pro změnu priority výpočtu lze využívat kulaté závorky, viz příklad Příklad 4.5.

		$a = $r * ($r + 1);

Speciální operátory pro definici přepisovacího pravidla (-->, -h>) budou popsány dále.
Funkce
Jelikož jazyk L2 v současnosti podporuje pouze číselné hodnoty, omezuje tak práci s barvami, které jsou důležitou součástí při grafické interpretaci. Pro kompenzaci tohoto omezení byly vestavěny globální pomocné funkce, se kterými je možné s barvami pracovat. Dále byly implementovány další matematické funkce. Identifikátory těchto pomocných funkcí začínají dvojitým podtržítkem (__).
## __rgb
Přebírá čtyři argumenty. První tří označují hodnotu kanálů pro definici barvy v modelu RGB v intervalu hodnot <0,255>. Čtvrtý argument obsahuje hodnotu alfa kanálu, který určuje průhlednost barvy: 0 – zcela průhledná barva, 255 – zcela neprůhledná barva. 
Výstupem funkce je číslo, které kóduje barvu do intervalu <0,1).

## __hsv
Stejně jako __rgb přebírá čtyři argumenty, funkce ale předpokládá předání hodnot kanálů pro model HSV. První argument – Hue je v intervalu <0,360), druhý a třetí argument pro Saturation a Value pak v rozsahu <0,1). Čtvrtý argument má stejný význam jako u __rgb.
Výstupem funkce je číslo, které kóduje barvu do intervalu <0,1).
## __xC
Funkce umožňuje násobit číslo reprezentující barvu skalárem. Například výstup výrazu:
__xC(255, __rgb(1, 1, 1, 1))

představuje neprůhlednou bílou barvu.
## __XC
Funkce násobí dvě čísla reprezentující barvu po složkách. Například výstup výrazu:
__XC(__rgb(255, 255, 1, 1), __rgb(1, 1, 255, 255))

představuje neprůhlednou bílou barvu.
## __random
Funkce nepřebírá žádný parametr a vrací náhodnou hodnotu z intervalu <0;1).
## __pow
Funkce vrací první předaný argument umocněný mocnitelem předaným jako druhý argument funkce.
Moduly a řetězce
Pojmy modul a řetěz mají stejný význam jako v teorii L-systémů, viz výše kapitolu L-systémy. Rozlišujeme dva druhy modulů:
	moduly s parametry,
	moduly s argumenty (aktuálními parametry).

Syntaxe modulu se skládá z identifikátoru symbolu a argumentů ve formě matematických výrazů oddělených čárkou, resp. parametrů ve formě identifikátorů (bez znaku dolaru). Seznam argumentů, resp. parametrů, je třeba uzavřít do kulatých závorek. Pro moduly platí, že:
	seznam argumentů, resp. parametrů, je nepovinný;
	kulaté závorky jsou nepovinné pro moduly bez seznamu argumentů, resp. parametrů.

Jak bylo řečeno výše, moduly s argumenty se mohou vyskytovat v řetězcích v roli axiomu nebo následníka přepisovacího pravidla. Moduly s parametry pak v roli předchůdce přepisovacího pravidla.
Řetězce se pak skládají z modulů s argumenty. Moduly je třeba oddělit mezerou, pokud předcházející modul řetězce nepoužívá závorky. Příklad Příklad 4.6 zobrazuje validní řetězce. První dva jsou si ekvivalentní.

		F($a/2) L($angle) F($a/2) R($angle) R($angle) F($a/2) L($angle) F($a/2);

F($a/2)L($angle)F($a/2)R($angle)R($angle) F($a/2)L($angle)F($a/2);

F L F()R()R F()L F; 


## Zásobníkové symboly
Řetězce v jazyce L2 obsahují speciální moduly, které rozšiřují základní funkcionalitu L-systémů. Prvními z nich jsou symboly zásobníku, viz kapitolu Grafická interpretace.  Symboly [ a ] by v L2 nebyly validní, viz výše, bez vnitřní syntaktické podpory kompilátoru; vestavěná podpora navíc validuje správné uzavření zásobníku v daném řetězci. Řetězec:

F($a/2)][ L($angle) F($a/2);

by byl bez této kontroly validní. Symboly zásobníku pak navíc vytvářejí podstromy AST reprezentující následníky přepisovacích pravidel a je tak usnadněno genetické křížení pravidel, viz kapitolu Evolver.
## Sub-L-systémy a přímá volání
Další speciální symboly umožňují volání derivace dalšího L-systému přímo při derivaci řetězce. Prvním z nich je symbol sublsystem, který umožňuje podporu Sub-L-systémů podobně, jako definoval [21]. Tento symbol onačí následující modul jako volání Sub-L-systému.
Následník v pravidle  p_11 z příkladu Příklad 2.9 lze v jazyce L2 zapsat následovně:

I [ sublsystem I(B, 1)] A;


Sub-L-systémy ani přímá volání nepodporují atribut scale jako v [21], z důvodu zmíněným v kapitole L+C. Jazyk L2 podporuje vynechání argumentů při Sub-L-systémovém i při přímém volání. V tomto případě je pak Sub-L-systém volán podle jeho výchozí deklarace. Zápis:
sublsystem I(, 2);

způsobí volání L-systému I s jeho v deklaraci definovaným axiomem. Dále způsobí, že při každé derivaci řetězce se uskuteční dvě iterace sub-L-systému. Druhý argument může nabývat pouze celočíselné kladné hodnoty a podobně jako s axiomem, lze vynechat.
Nový způsob, kterým L2 nabízí volání derivace přímo z řetězce, je přímé volání L-systému. Syntaxe je podobná jako u volání sub-L-systému, ale s klíčovým slovem call:
I [ call I(B, 1)] A;

Toto volání nezpůsobí oddělenou derivaci rodičovského a synovského L-systému, ale výsledek derivace L-systému I je přímo vložen do řetězce, ze kterého je přímé volání uskutečněno. Při další derivaci se na tyto symboly aplikují přepisovacího pravidla rodiče, nikoli L-systému I.
Pokud bychom využili přímého volání místo volání v rámci sub-L-systému v příkladu Příklad 2.10, pak by druhá iterace zapásaná v L2 vypadala takto:
I [ B I ] I [ call I(B, 1)] A;

## Abeceda
Deklarace abecedy slouží pro určení abeced, které bude program v následných L-skriptech využívat. Syntaxi pro definici abecedy vypadá následně:

alphabet id_abecedy {
   id_symbolu1, id_symbolu2
};

Vyjmenování symbolů není povinné, ale v budoucnosti bude sloužit pro odlišení uživatelských symbolů od symbolů, které mají interpretační význam. Deklarace abecedy může proběhnout v globálním kontextu programu i v kontextu L-skriptu.
L-systém
L-systém je základní stavební jednotkou v jazyce L2. Syntaxe vypadá následovně:

lsystem ID_l_systemu(axiom, počet_iterací) using ID_abecedy {
   // Tělo L-systému
};

Za klíčovým lsystem následuje jeho identifikátor. V kulatých závorkách je jako první argument řetězec, určující axiom L-systému, druhý argument pak určuje počet derivací, které je třeba při spuštění vykonat. Následuje klíčové slovo using, za kterým je uveden identifikátor abecedy, kterou L-systém používá. Příkazy ve složených závorkách pak určují tělo L-systému.
V těle L-systému lze iniciovat proměnné a deklarovat přepisovací pravidla, kterým se věnují následující řádky.
Přepisovací pravidla
Jazyk L2 podporuje dva druhy pravidel, pravidla klasická, označme je jako schématická a pravidla interpretační, viz kapitolu L+C. Pro jejich deklaraci se používají operátory --> pro pravidla schématická a –h> pro pravidla interpretační. Syntaxe pravidla vypadá následně:
Přechůdce --> následník;

Syntaxe pro interpretační pravidla je vždy až na operátor shodná. Příklad Příklad 4.7  ukazuje L-systém pro generování Kochovy vločky s použitím schematických a interpretačních pravidel.

lsystem KochFlake(F(1) R R F(1) R R F(1), 3) using Turtle2D {
      $_step = 0.1;
      $_stroke = 0.005;
      $_color = __rgb(0,0,0,255);
      $_angle = 60;

      F(a) --> 
F($a / 2) L F($a / 2) R R F($a / 2) L F($a / 2);
      F(a) -h> F($_step * $a, $_stroke, $_color);
      L -h> L($_angle);
      R -h> R($_angle);
   };

Jazyk podporuje stochasticky generovaná pravidla. Syntaxe následníka pak vypadá následně:
řetězec1 : pravděpodobnost1 | řetězec2 : pravděpodobnost2 | …
Jazyk podporuje zadání několika následníků pro stejného předka a to dvěma způsoby:
	explicitně uvést pravidla se stejným následníkem,
	pomocí operátoru roury (|).
Předchozí způsoby lze kombinovat. Příklady Příklad 4.8  a Příklad 4.9 jsou si ekvivalentní.

		A(a) --> B($a/2) | C($a/3);

		A(a) --> B($a/2); 
A(a) --> C($a/3);

Pravděpodobnost vybrání pravidla je dána vztahem v definici Definice 4.1, ze které je vidět, že pravděpodobnostní číslo nemusí být pouze z intervalu <0,1).

		Je dána V={v_1,v_1,…,v_m} značí abecedu L-systému a W množinu všech slov nad V. Je dáno pravděpodobnostní číslo r_^λ ϵ R^+ pro symbol λ∈V. Dále W^λ⊆W značí množinu všech možných nástupců  přepisovacích pravidel pro symbol λ a n je počet prvků W^λpak:
P_i^λ=(r_i^λ)/(∑_(j=0)^n▒r_j^λ )
je pravděpodobnost vybrání i-tého nástupce z W^λ pro přepis symbolu λ v derivaci řetězce.

## L-skript
L-skripty v jazyce L2 slouží pro logické zapouzdření L-systémů, které mezi sebou mají logickou vazbu a mohou se při derivaci využívat v rámci volaní přes příkaz call nebo sublsystem. Následuje syntaxe L-skriptu:

lscript ID_L_skriptu {

   // tělo L-skriptu
   // inicializace proměnných, deklarace L-systémů, ...

   // označení prvotního volání při derivaci L-skriptu
   main call ID_lsystemu();
};

Klíčové slovo lscript  následuje identifikátor a blok těla L-skriptu.  Tělo L-skriptu musí obsahovat přímé volání L-systému, který má být spuštěn jako první při zavolání derivace skriptu. Přímé volání předchází klíčové slovo main a značí ho jako hlavní. Z povinnosti uvést hlavní volání vyplývá, že L-skript musí obsahovat minimálně jednu deklaraci L-systému obsaženého právě v hlavním volání.
Spuštění derivace
Spuštění derivace je uskutečněno příkazem derive, za kterým následuje identifikátor L-skriptu:
derive ID_L_skriptu;

Nyní je již možné uvést kompletní příklad L-skriptu, který generuje Kochovu vločku, viz příklad Příklad 4.10. Příkaz derive může být použit pouze v globálním kontextu programu.

lscript KochFlakeScript {
   alphabet Turtle2D {
      F, L, R
   };

   $scale = 1;
   lsystem KochFlake(F(1) R R F(1) R R F(1), 3) using Turtle2D {
      $_step = 0.1 * $scale;
      $_stroke = 0.005 * $scale;
      $_color = __rgb(0,0,0,255);
      $_angle = 60;
      F(a) --> 
         F($a / 2) L F($a / 2) R 
         R F($a / 2) L F($a / 2);
      F(a) -h> F($_step * $a, $_stroke,  $_color);
      L -h> L($_angle);
      R -h> R($_angle);
   };

   main call KochFlake();
};

derive KochFlakeScript;

## Kontext proměnných
Jazyk L2 je jazyk s lexikálním určením doby platnosti proměnných , stejně jako jazyk C nebo JavaScript. Takové jazyky se vyznačují tím, že proměnné patří do lexikálního kontextu programu. Nový kontext je tvořen každým blokem kódu (značeným složenými závorkami) a následníkem v přepisovacích pravidlech. Rozdíl od ostatních jazyků s lexikálním určením doby platnosti spočívá ovšem v tom, že není možné modifikovat proměnnou, která patří do nadřazeného kontextu. Pokud překladač identifikuje počátek nového bloku, pak do jeho kontextu zkopírován kontext nadřazený a nový kontext pracuje pouze s touto kopií.
Include
Dalším příkazem jazyka L2 je možné vkládat obsah souborů obsahujících kód v L2 do druhého. Syntakticky je tento příkaz určen klíčovým slovem include, za kterým následuje jméno souboru v jednoduchých nebo složených uvozovkách:
include 'název_souboru';
