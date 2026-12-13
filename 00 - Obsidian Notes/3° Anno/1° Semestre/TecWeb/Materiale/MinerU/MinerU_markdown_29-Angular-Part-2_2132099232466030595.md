## ANGULAR: PART II

Luigi Libero Lucio Starace, PhD 

luigiliberolucio.starace@unina. 

https://luistar.github.io; https://www.squids.unina. 

https://www.docenti.unina.it/luigiliberolucio.stara 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/b0cc5c3f-7f4c-48ee-af5d-6792823ec83d/343a67ce215ed348a19954bd85c9faf1e5ffac4a907ff456ca8f4de211863e00.jpg)


## PREVIOUSLY, ON WEB TECHNOLOGIES

• In Lect. 28, we startedlearning aboutAngular 

• Weknow whatComponentsare, howto use the built-in Router, and howto manage input() and output()from Component 

• Today, we’llsee some otherimportantfeatures of the Angular Framework. Notably: 

• Forms 

• Services and DependencyInjection 

• More aboutthe Angular Router (securing routes) 

• HTTP Client 

• Signals 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/b0cc5c3f-7f4c-48ee-af5d-6792823ec83d/9ce08c1520826f68f00fa1dc4f16fac1e26620c2077c178942bf91a008c72558.jpg)


## ANGULAR FORMS

• Forms are in manycases the preferredway of getting user input 

• In Angular, forms can be handledin twoways: 

• Template-drivenforms: associations betweenComponent data and form are definedimplicitly, via template directives 

• Reactive forms: associations betweenComponent data and form are defined explicitly in the componen 

• Signal forms: the form is built around a signal-based data model, providin reactive access to field values, validation and form state (stable in Angular 22 

## ANGULAR FORMS

## Let’s add a Login form to our app. We’ll start by creating a compone

## @luigi ➜ D/O/T/W/2/e/2/angular-app $ ng generate component login

We associate the component with a new Routeon the /loginpath 

```txt
{ // new Route in app.routes.ts
    path: "login",
    title: "Login",
    component: LoginComponent
} 
```

Last, we add a link in the app.component.tstemplate 

```txt
// in the template for the Component, before <router-outlet/>
<a routerLink="/login" routerLinkActive="active">Login</a> 
```

## ANGULAR FORMS: TEMPLATE-DRIVEN

```typescript
import { Component } from '@angular/core';
import { FormsModule } from '@angular/forms';

@Component({
    selector: 'app-login',
    standalone: true,
    imports: [FormsModule],
    template: './login.component.html',
   (styleUrl: './login.component.scss'
})
export class LoginComponent {
    user: string = "";
    pass: string = "";
}

<h1>Login</h1>
<form>
    <label for="usr">Username:</label>
    <input id="usr" name="usr"
    [(ngModel)]="user"/>
    <label for="pwd">Password:</label>
    <input id="pwd" name="pwd"
    type="password"
    [(ngModel)]="pass"/>
</form>
<p>
Username is <strong>{{user}}</strong>;
Password is <strong>{{pass}}</strong>
</p> 
```

## ANGULAR FORMS: TEMPLATE-DRIVEN

• The [(ngModel)]="pass" directiveis used to specify thatthe value of a form field is boundto a property(pass, in the example) of the component. 

• This [()] notationis also knownas «banana in a box» and represents a two-way binding: propertybindingand event binding 

## ANGULAR FORMS: TEMPLATE-DRIVEN

• As we typein the input, data in th component is updatedautomatically, and the template is updatedas well 

• If some change occurredto a propert in the component, the corresponding input field wouldautomaticallyupdate (two-way binding) 

• For example, try to initialize the user propertyto a differentvalue! 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/b0cc5c3f-7f4c-48ee-af5d-6792823ec83d/06f09d2ae10228b4a3cfd403383d9c0a5b3b4e2e7c0b80ec56fa7f16aef1451f.jpg)


Home | Counter | Login 

## Login

Username: 

Password: 

Username is ; Password is 

Luigi Libero Lucio Starace, Ph.D. - University of Naples Federico II - Web Technologies Course - Lecture 29 - Angular (Part II) 

## ANGULAR FORMS: REACTIVE APPROACH

```txt
import { Component } from '@angular/core';
import { FormControl, FormGroup, ReactiveFormsModule } from '@angular/forms';

@Component({
    selector: 'app-login',
    standalone: true,
    imports: [ReactiveFormsModule],
    template: './login.component.html',
   (styleUrl: './login.component.scss'
})
export class LoginComponent {
    loginForm = new FormGroup({
    //argument is initial value
    user: new FormControl(''),
    pass: new FormControl('')
    })
}

<h1>Login</h1>
<form [formGroup]="loginForm">
  <label for="usr">Username:</label>
  <input id="usr" formControlName="user"/>
  <label for="pwd">Password:</label>
  <input id="pwd" formControlName="pass" type="password"/>
  <button type="submit">Submit</button>
</form>
<p>
Username is
<strong>{{loginForm.value.user}}</strong>;
Password is
<strong>{{loginForm.value.pass}}</strong>
</p> 
```

## ANGULAR FORMS: SIGNAL FORMS

• Signal Forms were introduced in Angular 21 and became stable Angular 22. 

• The form data is represented by a writable Signa 

• The form() function creates a form structure based on the data mod 

• Form fields are bound to HTML elements using the FormFielddirective. 

• Angular automatically synchronizes the data model and t corresponding input fields 

## ANGULAR FORMS: SIGNAL APPROACH

```typescript
import { Component, signal } from '@angular/core';
import { form, FormField } from '@angular/forms/signals';

@Component({
    selector: 'app-login',
    imports: [FormField],
    templateUrl: './login.html',
   (styleUrl: './login.scss'
})
export class Login {
    protected readonly loginModel = signal({
    user: '', pass: '' 
    });
    protected readonly loginForm =
    form(this.loginModel);
}

<h1>Login</h1>
<form>
    <label for="usr">Username:</label>
    <input id="usr" [formField]="loginForm.user"/>
    <label for="pwd">Password:</label>
    <input id="pwd" type="password"
    [formField]="loginForm.pass"/>
</form>
<p>Username is <strong>{{loginModel().user}}</strong></p> 
```

## ANGULAR FORMS: SUBMISSIONS

```typescript
export class LoginComponent {
    loginForm = new FormGroup({
    user: new FormControl(''), pass: new FormControl(''))
    })
    onSubmit() {
    alert(`Username: ${this.loginForm.value.user}
    Password: ${this.loginForm.value.pass}`);
    }
}

<form [formGroup]="loginForm" (ngSubmit)="onSubmit()">
    <input id="usr" formControlName="user"/>
    <input id="pwd" formControlName="pass" type="password"/>
    <button type="submit">Submit</button>
</form>
<p>
Username is <strong>{{loginForm.value.user}}</strong>;
Password is <strong>{{loginForm.value.pass}}</strong>
</p>

Luigi Libero Lucio Starace, Ph.D. - University of Naples Federico II - Web Technologies Course - Lecture 29 - Angular (Part II) 
```

## ANGULAR FORMS: SUBMISSION

Login 

Home | Counter | Login 

## Login

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/b0cc5c3f-7f4c-48ee-af5d-6792823ec83d/7017fc2a36a0fb68d9455e783de3ae3fcb0846f1f43a111c68744687807659bd.jpg)


Username: 

Password: 

Submit 

Username is ; Password is 

## SERVICES AND DEPENDENCY INJECTION

## INTRODUCING SERVICES

• Weknow thatclasses in oursoftware should do one thing and do it right. This increases modularityand reusability. 

• Components in Angular should be only responsible for enabling t user experience: template, styles, and logic that mediates between view and the application logi 

## ANGULAR: SERVICES

• Services are classes thatprovidefunctionalitythatcan be used in multiple parts of an application 

• Services are notassociated directlywith user experience • No template, no styles. Just logic, thatcan be invokedwheenneeded 

• Services are great for tasks such as fetching data from a REST API, logging, validatingdata, etc… 

• These kinds of tasks are likely to be requiredin differentparts of the application 

## DEPENDENCY INJECTION (DI)

• Angular leverages the DI pattern to make it easy for applicationcode to obtaininstances of its dependecies(e.g.: Services it needs) 

• The goal of DI is to separate the concerns of (1) constructing dependenciesand (2) using them, improvingdecoupling 

• In the Angular DI system tworoles exist: 

• dependencyconsumer(i.e.: the code we write) 

• dependencyprovider(generallymanagedby Angular) 

## ANGULAR: CREATING SERVICES

## • The @Injectabledecorator is used to mark the CalculatorServiceas somethingthat can be injectedinto a component as a dependenc

```typescript
import { Injectable } from '@angular/core';
@Injectable({
    providedIn: 'root' //available everywhere in the app (root injector)
})
export class CalculatorService {
    sum(x: number, y: number): number { return x+y; }
} 
```

## ANGULAR: INSTANTIATING SERVICES

## Dependenciescan be instantiatedusing the inject() method

```typescript
import { Component, inject } from '@angular/core';
import { CalculatorService } from '../calculator.service';

@Component({
    selector: 'app-home-page',
    standalone: true,
    imports: [],
    template: "<p>The sum is <strong>{{sum}}</strong></p>",
    styleUrl: './home-page.component.scss'
})
export class HomePageComponent {
    private calculatorService = inject(CalculatorService);
    sum = this.calculatorService.sum(1234, 4321);
} 
```

## ANGULAR: INSTANTIATING SERVICES

## Dependenciescan also be injectedby declaring themin class constructors

```typescript
import { Component } from '@angular/core';
import { CalculatorService } from '../calculator.service';

@Component({
    selector: 'app-home-page',
    template: "<p>The sum is <strong>{{sum}}</strong></p>",
    styleUrl: './home-page.component.scss'
})
export class HomePageComponent {
    sum = 0;
    constructor(private calculatorService: CalculatorService){
    this.sum = this.calculatorService.sum(1234, 4321);
    }
} 
```

## CONTROLLING ACCESS TO ROUTES

## CONTROLLING ACCESS TO ROUTES

• A common task whenhandlingRouting is to ensurethatonlyauthorized users access certain routes 

• With the Angular Router, this can be done using Route Guard 

• Route Guardsare functions that are invoked by Angular to determi whether the user is allowed to perform certain operations (e. canActivate, canMatch, canLoad, canDeactivate,…) on a Rout 

• Guards are specified as properties of Routeobjects 

• Multiple guards can be specified for a Route. Angular executes a guards in parallel, and the action can be performed only if all guar return true. 

## CREATING A GUARD

@luigi ➜ D/O/T/W/2/e/2/angular-app $ ng generate guard authorization ? Which type of guard would you like to create? CanActivate CREATE src/app/authorization.guard.spec.ts (497 bytes) CREATE src/app/authorization.guard.ts (137 bytes) 

```typescript
import { AuthService } from './auth.service';
export const authorizationGuard: CanActivateFn = (route, state) => {
    return true;
}; 
```

## CREATING A GUARD

```typescript
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { AuthService } from './auth.service';

export const authorizationGuard: CanActivateFn = (route, state) => {
    const router = inject(Router);
    const authService = inject(AuthService);
    if(authService.isUser LoggedIn()){
    return true; //user is authorized
    } else {
    router.navigateByUrl("/login"); //redirect to login
    return false; //user is not authorized
    }
};

{ //in app.routes.ts
    path: "counter",
    title: "Counter",
    component: CounterPageComponent,
    canActivate: [authorizationGuard]
} 
```

## USING GUARDS

• Guard functions can returna booleanvalue or an UrlTreeobject 

• true means that the guard is satisfied an navigationmay proceed 

• false whenthe guard is not satisfied and the action may not be performed 

• an UrlTreeobject means thatRouter should redirectto thatURL 

• Whenmultiple guards are set, you should always returnan UrlTreeto redirect, and not use the Router.navigate() methodsdirectlylike in the exampleshownin the previousslide 

• Whenmultiple guards are executedin parallel, if twoof themredirect, you may have race conditions! 

## HTTPCLIENT AND INTERCEPTORS

## HTTPCLIENT

• Angularprovidesan API to performHTTP requests 

• It’s implementedin the HttpClientservice class 

• To use HttpClient, we need to configure it using dependency injectio 

```typescript
//in app.config.ts
export const appConfig: ApplicationConfig = {
    providers: [
    provideHttpClient(), //add the providers using this dedicated helper function
    provideRouter(routes)
    ]
}; 
```

## USING HTTPCLIENT

• HttpClientcan thenbe instantiatedas a dependencyof ourservices and components(e.g.: using inject() or by declaring it in a class constructor) 

```typescript
import { HttpClient } from '@angular/common/http';
import { Injectable } from '@angular/core';

@Injectable({
    providedIn: 'root'
})
export class RestBackendService {
    constructor(private http: HttpClient) {}
    //This service can now make HTTP requests via `this.http`
} 
```

## MAKING HTTP REQUESTS

```typescript
@Component({
    selector: 'app-cat-facts',
    standalone: true,
    template: `<h1>Cat Facts</h1>
    <button (click)="loadCatFact()">Click here to load a cat fact</button>
    <p>{{catFact()}}</p>
})
export class CatFactsComponent {
    constructor(private http: HttpClient) {}
    catFact = signal("");
    loadCatFact(){
    let url = "https://catfact.ninja/fact";
    this.http.get<{fact: string, length: number}>(url).subscribe(data => {
    this.catFact.set(data.fact);
    });
    }
} 
```

## USING HTTPCLIENT: OBSERVABLES

• HttpClientprovides methods corresponding to the different HTTP ver used to make request 

• Each methodreturnsan Observablefrom the RxJS library 

• Reactive Extensions Library for JavaScript 

• Angular uses Observablesto manage manyasync operations 

• In some ways, Observableare similar to Promises. In a nutshell: 

• Promises can resolve (or reject) only once. In otherwords, theyasynchronously emit a single value (or error) 

• Observables can asynchronouslyemit multiple values over time 

## PROMISES: REDUX

```typescript
let promise: Promise<number> = new Promise((resolve, reject) => {
    let num = Math.random();
    setTimeout( () => {
    if(num < 0.5){
    resolve(num);
    } else {
    reject(new Error(`You were unlucky! ${num}`));
    }
}, 2000); //run the callback in 2 seconds
});

promise.then( (data) => {
    console.log(`Promise resolved returning ${data}`);
}).catch( err => {
    console.log(`Promise rejected with ${err}`);
}); 
```

## WORKING WITH OBSERVABLES

• Just as with Promises, you needto providecallbacks to executewhen some events occur. 

• This is done by subscribing to the Observable 

```javascript
observable.subscribe({//provide a Subscriber object
next(value){//executed when the a value is emitted by the Observable
console.log(`Observable emitted value ${value}`);
},
error(err){ //executed when an error is emitted by the Observable
console.log(`Observable emitted an Error: ${err}`);
},
complete(){ //executed when the Observable is done (will not emit any more values)
console.log("Observable finished emitting values");
}); 
```

## CREATING AN OBSERVABLE

• The argumentpassed to the Observableconstructoris the functionto executeuponsubscription 

```typescript
import { Observable } from "rxjs";

const observable = new Observable<number>( (subscriber) => {
    setTimeout( () => {
    let num = Math.random();
    if(num < 0.5){
    subscriber.next(num);
    } else {
    subscriber.error(new Error(`You were unlucky! ${num}`));
    }
    subscriber.complete();
}, 2000)
}); 
```

## CREATING AN OBSERVABLE

```typescript
import { Observable } from "rxjs";
const observable = new Observable<number>( (subscriber) => { /*...*/ });
observable.subscribe({
    next(value){ console.log(`Observer emitted value ${value}` )},
    error(err) { console.log(`Observer emitted an Error: ${err` )},
    complete() { console.log("Observer finished emitting values")}
}); 
```

@luigi ➜ D/O/T/W/2/e/2/a/src $ tsc .\observables_example.ts @luigi ➜ D/O/T/W/2/e/2/a/src $ node .\observables_example.js Observer emitted value 0.33397894647355697 Observer finished emitting values @luigi /2/a/src $ node .\observables_example.js Observer emitted an Error: You were unlucky! 0.620240538767127 @luigi ➜ D/O/T/W/2/e/2/a/src $ 

Notice that errors are consideredas completions! complete()will not be called whenerrorsoccur! 

## OBSERVABLES: EMITTING MULTIPLE VALUES

```typescript
import { Observable, Subscriber } from "rxjs";

const observable = new Observable<number>( subscriber => {
    helper(subscriber, 1);
});

function helper(subscriber: Subscriber<number>, level: number){
    setTimeout( () => {
    let num = Math.random();
    if(level > 3){ subscriber.complete(); return; }
    if(num < 0.8) {
    subscriber.next(num);
    helper(subscriber, level+1); //recursion
    } else { subscriber.error(new Error(`You were unlucky! ${num}`)); }
}, 1000);
} 
```

## OBSERVABLES: EMITTING MULTIPLE VALUES

```javascript
const observable = new Observable<number>( (subscriber) => { /*...*/ }); 
observable.subscribe({
    next(value){ console.log(`Observer emitted value ${value}` )}, 
    error(err) { console.log(`Observer emitted an Error: ${err` )}, 
    complete() { console.log("Observer finished emitting values")} 
}); 
```

@luigi ➜ D/O/T/W/2/e/2/a/src $ node .\observables_example.js Observer emitted value 0.6982903488018062 Observer emitted value 0.5713928193844571 Observer emitted value 0.005029574874092724 Observer finished emitting values @luigi ➜ D/O/T/W/2/e/2/a/src $ node .\observables_example.js Observer emitted value 0.09009756551320991 Observer emitted an Error: Error: You were unlucky! 0.8901570954122466 @luigi ➜ D/O/T/W/2/e/2/a/src $ 

## SETTING UP HTTPCLIENT

• Wecan customize manyHttpClientfeatures (see setup guide) whenwe configure its DI providers: 

• Wecan use withFetch() to use the Fetch API instead of XMLHttpReques 

• Wecan configure Interceptors 

```typescript
export const appConfig: ApplicationConfig = {
    providers: [
    provideHttpClient(
    // withFetch(), use Fetch API instead of XMLHttpRequests (default in v22)
    withInterceptors([authInterceptor])
    ),
    provideRouter(routes)]
}; 
```

## INTERCEPTORS

• Interceptorsare a form of middlewaresupportedby HttpClient 

• Same concept as middlewares in Express, butapply to outgoing requests! 

• Ultimately, interceptorsare functions that take as input 

• The currentoutgoingHttpReques 

• A next function, representingthe next step in the interceptorchain 

```typescript
function log(req: HttpRequest, next: HttpHandlerFn): Observable {
    console.log(req.url);
    return next(req);
} 
```

## INTERCEPTORS: USE CASES

## Interceptorscan be used to

• Add authentication headers to requests (e.g.: JWT tokens!) 

• Cache responses for a periodof time 

• Log outgoingrequests 

## • Interceptorsto use are declaredwhenconfiguring HttpClient

```typescript
export const appConfig: ApplicationConfig = {
    providers: [
    provideHttpClient(
    withInterceptors([loggingInterceptor, authInterceptor])
    )
    ]
} 
```

## ANGULAR: CHANGE DETECTION

## ANGULAR: CHANGE DETECTION

• Change detection is the mechanism through which Angular keeps t DOM synchronized with application stat 

• Angular needs to determin 

• Whento run change detection 

• Whichcomponents need to be checked 

• Checking only the relevant components is key to good performance. 

## ANGULAR: ZONELESS CHANGE DETECTION

• Historically, Angular relied on a library called Zone.js to detect async operations that could potentially modify application sta 

• Starting from v21, zoneless change detection is enabled by defaul 

• Angular relies on explicit notifications to schedule change detectio 

• Notifications can originate from 

• Updates to Signals consumed in templates 

• Execution of template event handler 

• Changes to component inputs 

• Explicit requests to perform change detectio 

## ANGULAR: CHANGE DETECTION STRATEGIES

• Angular supports two main change detection strategies fo components. 

• Eager: component is checked whenever change detection traversal reaches 

• OnPush: component is refreshed only when certain conditions are satisfie such as receiving new inputs or changes to Signals consumed in its templat 

• Starting from Angular 22, OnPush is the default strategy 

• Angular can skip component subtrees that do not require updati 

## ANGULAR: CHANGE DETECTION EXAMPLE

Home | Cat Facts | Counter | Login 

RouterLink 

## Cat Facts

RouterLink 

Click here to load a cat fact 

AppComponen 

RouterLink 

Very interesting fact about cats. 

Event! 

RouterLink 

RouterOutle 

CatFactsComponent 

catFact() is "Very interesting fact about cats." 

## ANGULAR: CHANGE DETECTION EXAMPLE

Home | Cat Facts | Counter | Login 

RouterLink 

RouterLink 

AppComponen 

RouterLink 

RouterLink 

RouterOutle 

## Cat Facts

Click here to load a cat fact 

Cats are pretty great. 

catFact.set("Cats are pretty great.") 

CatFactsComponent 

## SIGNALS

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/b0cc5c3f-7f4c-48ee-af5d-6792823ec83d/d9ea68be1a166487224d548dc72a953010eb0e539a67c14366b15511b927bdbd.jpg)


## ANGULAR SIGNALS

• Signals wereintroducedin Angular17 

• They granularly track how and where state is used throughout an a allowing Angular to further optimize rendering updat 

• In a nutshell, you can think of signals as variables that can also noti any interested consumers when their value chang 

• They are a way to achieve reactive programmin 

• A form of declarative programming based on asynchronous event processi 

• Using Signals allows Angular to avoid unnecessary change detectio checks and updated only the parts of the DOM that chang 

## CREATING AND UPDATING SIGNALS

• Signals can be writeableor read-only 

• Writeablesignals can be createdusing the signal() function 

• Whencreating a writeablesignal, we pass an initial value to signal() 

• Signals providean API for updatingtheirvalues 

• .set() allows to set a new value 

• .update()allows to compute a new value based on the previousone 

```javascript
export class CounterSignalComponent {
    count = signal(0); //initial value is zero
    handleClick() { this.count.update(value => value + 1); }
    handleReset() { this.count.set(0); }
} 
```

## USING SIGNALS: EXAMPLE

```typescript
import { Component, signal } from '@angular/core';

@Component({
    selector: 'app-counter-signal',
    standalone: true,
    template:
    <h1>Counter with Signals</h1>
    <button (click)="handleClick()">Click to Increment</button>
    <button (click)="handleReset()">Click to Reset</button>
    <p>{{count()}}</p> <!-- notice the ()! -->
})
export class CounterSignalComponent {
    count = signal(0); //initial value is zero, returns a function to get the value
    handleClick() { this.count.update(value => value + 1); }
    handleReset() { this.count.set(0); }
} 
```

## COMPUTED SIGNALS

• Computedsignals are read-only signals thatderive theirvalues from those of othersignals 

• Definedusing the computed() functionand a derivationfunction 

• Angularautomaticallykeeps themupdated, in a reactivefashion 

• Using .set() or .update()on themwill result in an error! 

```javascript
export class CounterSignalComponent {
    count = signal(0); //initial value is zero
    double = computed(() => this.count() * 2);
    //rest of the component omitted
} 
```

## EXAMPLE WITH COMPUTED SIGNALS

```typescript
import { Component, signal } from '@angular/core';

@Component({
    selector: 'app-counter-signal',
    standalone: true,
    template:
    <h1>Counter with Signals</h1>
    <button (click)="handleClick()">Click to Increment</button>
    <button (click)="handleReset()">Click to Reset</button>
    <p>Count: {{count()}} - Double: {{double()}}</p> <!-- notice the ()! -->
})
export class CounterSignalComponent {
    count = signal(0); //initial value is zero, returns a function to get the value
    double = computed(() => this.count() * 2);
    handleClick() { this.count.update(value => value + 1); }
    handleReset() { this.count.set(0); }
} 
```

## SIGNALS: EFFECTS

• Signals notifyinterestedconsumers whentheychange 

• An effect is a functionthatruns wheneversome signals change 

• Effects can be createdusing the effect() function 

```javascript
effect(() => {
    console.log(`Count value changed: ${this.count()}`);
}) 
```

• Effects always run at least once. 

• Whentheyrun, theykeep track of any signal theyread. 

• Wheneverany of these signals change, the effect is executedagain 

## SIGNALS: EFFECTS

## • Recall effects runat least once!

```javascript
export class CounterSignalComponent {
    count = signal(0); //initial value is zero
    double = computed(() => this.count() * 2);

    constructor(){
    effect(() => {
    console.log(`Count value changed: ${this.count()}`);
    })
    }

    handleClick() { this.count.update(value => value + 1); }
    handleReset() { this.count.set(0); }
} 
```

## REFERENCES

## • Angular Docs

https://angular.dev/overvie 

Relevantparts: Introduction: Essentials; In-depthGuides: Forms, DependencyInjection, Router, HTTP Clien Signals . 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/b0cc5c3f-7f4c-48ee-af5d-6792823ec83d/d923d5ff8ce75d49b882add8a678df14f06b765c9ade65c86ed8f4a3a65e25a3.jpg)
