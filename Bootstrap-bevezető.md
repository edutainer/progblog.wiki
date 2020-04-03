# Bootstrap bevezető 

## Hogyan ismerkedjünk a Bootstrap rendszerrel?

##### _Emlékeztető és némi kiegészítés azoknak akik követték a (HTML, Css, Js és) Bootstrap gyak. ill. elm. órákat (vagy  sem, de ha hozzáférnek az internethez, tudják mit lehet vele kezdeni). Másfelől,  "mély titok" (amit évekig rejtegettek előled az infó-tanarak) azoknak akik nem értek rá, hogy figyelemmel kövessék a terem kivetítőjén bemutatott múveleteket, és "annak alapos tanulmányozása után is(!), ugyan honnan tudnák már, hogyan lehetne kipróbálni a getbootstrap oldal dokumentációs fülén a Getting Started pontban található mintakódo(ka)t". Bocs!_
---------------------------------------------------------
Órán a példákból indultunk ki (examples fül), most a doksi **Getting started** pontjával kezdünk.

_**Hozzunk létre egy, lényegében megjelenítendő tartalom mentes HTML sablon oldalt, mely tartalmazza a bootstrap könyvtárral való ismerkedéshez szükséges hivatkozásokat, illetve a reszponzív megjelenítéséhez szükséges alapvető beállításokat!**_
> * getbootstrap.com
> * documentation fül
> * Bal sávon : Getting Started
>    * [Intrduction](https://getbootstrap.com/docs/4.4/getting-started/introduction/)-re kattint
>    * (Ja, és ha épp unatkozik, bele is olvas!) 
>    * [Starter template](https://getbootstrap.com/docs/4.4/getting-started/introduction/#starter-template)-et megkeresi.
>    * Készít egy új directory-t (mappa, folder, stb. kinek mi hangzik jobban)
>    * Abból megnyitja a VsCode-t (Win, Linux, Mac)
>    * VsCode-ban a bal sáv "fájlrendszer ablakának" heder részén a "New File" ikonra kattint: index.html
>    * A starter Template kódját az index.html-be másolja.
-------------------------------------------------------------------
-------------------------------------------------------------------
## navigation bar
_**Helyezzünk el egy navigációs sávot (navigation bar) az oldalunkon!**_
> * Bal sávon kattintsd a Components szekció alatt a Navigation pontot!
> * Válassz ki egy navigációs sáv mintát!  Másold annak kódját, vagyis a nav-elemet és annak tartalmát az index.html-be! 
> * Próbáld ki!

> `<nav class="navbar navbar-expand-lg navbar-dark bg-dark">`    
> `...`    
> `</nav>`    

_**Módosítsuk a nav elem valamely osztályát, majd ellenőrizzük az eredményt!**_    

_**A "nav-link" osztályú a-elemek href attribútumának értékeként adjunk meg elérhető url-eket, és ezeknek megfelelő szöveg tartalmat! A bootstrap feladat esetén, az éppen szerkesztés alatt álló .html fájlokat. Majd próbáljuk ki ezeket is!**_

-------------------------------------------------

## grid és justify

_**Hozzunk lére egy bootstrap sort, melynek a tartalma középre igazítva jelenik meg!**_    

> * írd be, h .row  és "azonnal" nyomj tab-ot! Ezt kell kapjad:    
> 	`<div class="row"></div>`    
> * row után space-szel elválasztva, kezd el gépelni a justify szót!    
> `<div class="row just"></div>`    
> * A megjelenő listából válaszd ki a "justify-content-center" szöveget!    
> *  Ezt kell kapjad:    
> `<div class="row justify-content-center"></div>`    

_**Ebbe a sorba helyezz el egy oszlopot, mely nagyméretű képernyő esetén 5 részt foglal a 12 oszlopos bootstrap griden, közepes méretnél 7, kis méretnél 9, ennél is kisebb (teló méret) eszközön pedig 11-et!**_

> * Vagyis az előző lépésben kapott div-elembe illessz be egy oszlop  elemet, vagyis egy másik, col-11, col-sm-9, col-md-7, col-lg-5 osztályú div-et, a fentihez hasonló módon!

> *  Ezt kell kapjad:    
> `<div class="row justify-content-center">`    
 ` ` `<div class="col-11 col-sm-9 col-md-7 col-lg-5">`    
 ` ` `</div>`    
`</div>`    

## kártya

_**Az így kapott div-elembe (mely az eszköz méretétől függő grid tartományt jelöl ki) illessz be egy kártyát!**_    
> * _**Bal sávon kattintsd a Components szekció alatt a Cards pontot!**_    
> * Itt keressük meg a [Card styles](https://getbootstrap.com/docs/4.4/components/card/#card-styles) című részt!
	
> * A [Border](https://getbootstrap.com/docs/4.4/components/card/#border) pont alatt, Válasszuk pl. a Secondary card title mintát és ennek kódját, másoljuk a fent létrehozott oszlop elembe!
> *  Ezt kell kapjad:     
>`<div class="row justify-content-center">`    
> ` ` `<div class="col-11 col-sm-9 col-md-7 col-lg-5">`    
> ` ` ` ` `<div class="card border-secondary mb-3">`    
> ` ` ` ` ` ` `<div class="card-header">Header</div>`    
> ` ` ` ` ` ` `<div class="card-body text-secondary">`    
> ` ` ` ` ` ` ` ` `<h5 class="card-title">Secondary...</h5>`    
> ` ` ` ` ` ` ` ` `<p class="card-text">Some qui...</p>`    
> ` ` ` ` ` ` `</div>`    
> ` ` ` ` `</div>`    
> ` ` `</div>`    
> `</div> `     

## bezárható alert box    

_**Szúrjunk be a fenti oszlop elembe, a kártya fölé egy bezárható alert box-ot!**_    
> * Bal sávon a _**Components**_ szekció alatt a ugorjunk a _**Alerts pontra!**_    
> * Keresd meg a [_**bezárható alert box**_](https://getbootstrap.com/docs/4.4/components/alerts/#dismissing) mintakódját!    
> * Szúrjunk be a fenti oszlop elembe, a kártya fölé    

>`<div class="row justify-content-center">`    
` ` `<div class="col-11 col-sm-9 col-md-7 col-lg-5">`    
` ` ` ` `<div class="alert alert-warning alert-dismissible fade show" role="alert">`    
` ` ` ` ` ` `<strong>Holy</strong> &nbsp; guacamole!.`    
` ` ` ` ` ` `<button type="button" class="close" data-dismiss="alert" aria-label="Close">`    
` ` ` ` ` ` ` ` `<span aria-hidden="true">&times;</span>`    
` ` ` ` ` ` `</button>`    
` ` ` ` `</div>`    
` ` ` ` `<div class="card border-secondary mb-3">`    
` ` ` ` ` ` `<div class="card-header">Header</div>`    
` ` ` ` ` ` `<div class="card-body text-secondary">`    
` ` ` ` ` ` ` ` `<h5 class="card-title">Secondary...</h5>`    
` ` ` ` ` ` ` ` `<p class="card-text">Some qui...</p>`    
` ` ` ` ` ` `</div>`    
` ` ` ` `</div>`    
` ` `</div>`    
`</div> `     

     <div class="row justify-content-center">
      <div class="col-11 col-sm-9 col-md-7 col-lg-5">
        <div class="alert alert-warning alert-dismissible fade show" role="alert">
          <strong>Holy</strong> &nbsp; guacamole!.
          <button type="button" class="close" data-dismiss="alert" aria-label="Close">
            <span aria-hidden="true">&times;</span>
          </button>
        </div> 
        <div class="card border-secondary mb-3">
          <div class="card-header">Header</div>
          <div class="card-body text-secondary">
            <h5 class="card-title">Secondary card title</h5>
            <p class="card-text">Some quick example text to build on the card title and make up the bulk of the card's content.</p>
          </div>
        </div>
      </div>
    </div>

_**Ellenőrizd, hogy minden ablakméret esetén középen jelenik-e meg! Azt is tapasztalnod kell, hogy minél kisebb az ablak, annál nagyobb részét tölti ki a kártya, illetve a felette elhelyezkedő "alert box".**_    

_**Módositsd az alert osztályba is tartozó elem alert-warning osztályát, alert-prinary osztályra!**_    

***

## login form
_**Illesszünk be egy egyszerű "login form" mintakódot a `kártya törzs részébe`!**_

> * A bal sávon a Components szekció alatt kattintsuk le a Forms pontot!
> * Itt másoljuk ki az [Overview című részben](https://getbootstrap.com/docs/4.4/components/forms/#overview) szereplő mintát,
> * majd illesszük be a card-body osztályú elembe, a card-title osztályú elem alá!
### email form-group
_**Az email form-group belsejében elhelyezett elemeket módosítsuk a következők alapján!**_
_**Az input elemben:**_
* A _**name, és id**_ attribútum értéke _**"loginEmail"**_ legyen,
* _a **placeholder** pedig _**"Enter email"**!_
 
 _**Az "emailHelp" id attribútummal ellátott elem tartalmát fordítsuk magyarra!**_
 
_Az **email group**, **label** elemének_
*  _**for** attribútumának értékét állítsa be a hozzárendelendő inputmezőnek megfelelően,_
*  _tartalma "Email" legyen!_
>`<div class="form-group">`    
    ` ` `<label for="loginEmail">Email</label>`    
    ` ` `<input name="loginEmail" type="email"`    
    ` ` ` ` `class="form-control" id="loginEmail"`    
    ` ` ` ` `placeholder="Enter email">`    
    ` ` ` ` `<small id="emailHelp" class="form-text `    
    ` ` ` ` `text-muted">Bizalmasan kezeljük.</small>`    
`</div>`
### jelszó form-group
_**A **jelszó** bekérésére létrehozott **group label** elemének**_
*  _**tartalma** legyen "**jelszó**",_
*  a **többi benne található** elemet módosítsa **hasonló "logikával" mint** ahogy a fent említett **email group** elemeit módosítottuk.

>`<div class="form-group">`    
    ` ` `<label for="loginPassword">Jelszó</label>`    
    ` ` `<input name="loginPassword"`    
    ` ` ` ` `type="password" class="form-control"`    
    ` ` ` ` `id="loginPassword"  
placeholder="Password">`    
`</div>`

### submit" gomb

_**A "submit" gomb felirata "Belépés" legyen!**_

> `<button type="submit" class="btn btn-primary">Belépés</button>`

*** 

_**És így tovább, próbálj ki minél több mintakódot és próbáld variálni, kedved szerint!**_
