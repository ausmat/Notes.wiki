### Menu
- [CLI](https://github.com/ausmat/Notes/wiki/Angular#cli)
- [Routing](https://github.com/ausmat/Notes/wiki/Angular#routing)
- [Modules](https://github.com/ausmat/Notes/wiki/Angular#modules)
- [NgModules](https://github.com/ausmat/Notes/wiki/Angular#ngmodule)
- [Components](https://github.com/ausmat/Notes/wiki/Angular#components)
- [Directives](https://github.com/ausmat/Notes/wiki/Angular#directives)
- [Observables/RXJS](https://github.com/ausmat/Notes/wiki/Angular#observablesrxjs)

## CLI

**ng generate | ng g**
- Generates a new fils
  - _c/component_ 
  - _m/module_ 
  - _p/pipe_
  - _-m name_ - Import module to provided module.
  - _--flat_ - Don't create new folder.
  - _e/enum_
  - _d/directive_

_Examples:_
- ng g c products/product-detail.component --flat
- ng g m products/product.module -m app.module 

**ng new**
- Create new project
- _--routing_ - Add routing module

**ng serve**
- Build and run server. 
- Can be added to 'npm start' in packages.json
- Add -o/-open/--open to open default browser
- _--port/-port/-p_ - Specifies port.

**ng test/ ng e2e**
- Run tests

**ng build**
- Builds the app and puts the files in the dist folder.
- _--prod_ - To minify, perform tree shaking and pre-compile templates
- _--base-href_ - Base url for the application. 

## Routing
- Webserver URL rewriting??
- RouterModule.forRoot([], { useHash: true })
- use obserable instead of snapshot if parameter changes without leaving page
- Route in code: 
  1. Import Router.
  2. Call: this._router.navigate(['/home']);
- Routes registered in order of occurance.
- Route module import order matters.
- RouterModule.forChild so that it doesnt get registered a second time.

## Other
- \+ convert string to numeric
- find

## Modules
- App.Module must import BrowserModule
- CommonModule: Directives like NgIf/NgFor
- RouterModule: Routing

## NgModule
- Import: Modules. Registers based on order.
- Declarations: Components
- Exports: Modules
- Providers: Services
- Bootstrat: startup Component. Only 1 in app.module

## Components
- Data transfer: Input, Output or Template Variables.

## Directives
- Structural Directives (*): Change the shape of the DOM. Add or remove elements. Ex: *ngFor, *ngIf

**ngIf**: Doesn't render Element

**ngFor**:

**[Hidden]=""**: Renders element

**ngSwitch**: 
```javascript
  <div [ngSwitch]="event?.time">
    <span *ngSwitchCase="'8:00 am'">Early Start</span>
    <span *ngSwitchCase="'10:00 am'">Late Start</span>
    <span *ngSwitchDefault>Normal Start</span>
  </div>
```
**ngClass**: Can call function that returns object, string of classes or array of classes.

**ngStyle**

## Observables/RXJS
- map and filter.
- Observable:
```
getNums(){
  return Observable.create(observer => {
     const ws = new WebSocket('ws://localhost:3030');
     ws.addEventListener('message', message => {
         observer.next(Number(message.data));
     });
  });
}
```
- async Pipe: {{ observable | async }}
- .pipe:
```
   getTrippleNums() {
      return this.getNums().pipe(map( (x:number) => x * 3));
   }
```
- Subscribe to observable:
` this.numberSvc.getTrippleNums().subscribe(data => console.log(data));`

- NgRx/Redux: Subscribe to changes in application state stored in a service. Component updates when data changes in service it is subscribed to.