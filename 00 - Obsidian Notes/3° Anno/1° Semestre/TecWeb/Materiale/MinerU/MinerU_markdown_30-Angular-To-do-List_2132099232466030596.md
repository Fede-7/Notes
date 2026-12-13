## BEFORE WE START: IMPORTANT NEWS

## • Tomorrow therewill be no Web Technologies lecture!

• An industryseminar will take place in the slot allocated for our lecture • STMicroelectronics, 10.30 – 12.30 in Room CL-T-2 

• You’restrongly encouragedto attend! 

• The second partialexam will likely take place on december22 • More details will follow in the coming day 

## ANGULAR: TO-DO LIST APP

Luigi Libero Lucio Starace, PhD luigiliberolucio.starace@unina.i https://luistar.github.io; https://www.squids.unina. https://www.docenti.unina.it/luigiliberolucio.stara 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/14298858-0ebf-4422-93a0-d0b12b3ba59e/384275742ebc264b7063a12adc8dfe9a7cb6926d4ac3904c4c11eab34cade299.jpg)


## A LITTLE NOTE ON SERVICES

## • BeforeAngular 22, services weredeclaredusing @Injectable

```typescript
import { Injectable } from '@angular/core';
@Injectable({
    providedIn: 'root' //available everywhere in the app (root injector)
})
export class CalculatorService {
    sum(x: number, y: number): number { return x+y; }
} 
```

• Starting from Angular 22, @Injectableis still supported, but services can nowbe declaredalso using thenew@Service decorator 

## THE @SERVICE DECORATOR

```typescript
import { Injectable } from '@angular/core';
@Injectable({
    providedIn: 'root' //available everywhere in the app (root injector)
})
export class CalculatorService {
    sum(x: number, y: number): number { return x+y; }
} 
```

```typescript
import { Service } from '@angular/core';
@Service()
export class CalculatorService {
    sum(x: number, y: number): number { return x + y; }
} 
```

## THE @SERVICE DECORATOR

• Previously, @Injectable()indicated that a class could participate i dependency injection 

• The providedInproperty determined where it was automatically provid 

• Angular now offers a dedicated decorator that more explici communicates the architectural role of a servic 

• @Injectable()remains supported and is not deprecate 

## AUTOMATIC PROVISIONING AND LIFECYCLE

• By default, a class with @Service() is registered with the root injecto 

• Singleton: a shared instance is available throughout the application by defau 

• Lazy instantiation:the instance is created when first requeste 

• Automatic provisioning:no manual registration in a providersarray is required 

• Tree-shakability: unused services can be removed from the production bundl 

## NG CLI (ANGULAR v22+)

• By default, the ng generatecommandwill use @Service 

• You will needthe --injectableoption if you wantto auto-generate an Injectable() 

@luigi ➜ D/O/angular-app $ ng generate service calculator 

@luigi ➜ D/O/angular-app $ ng generate service calculator --injectable 

## @SERVICE vs @INJECTABLE

<table><tr><td>Feature</td><td>@Injectable()</td><td>@Service()</td></tr><tr><td>Root provisioning by default</td><td>No</td><td>Yes</td></tr><tr><td>Singleton at root level</td><td>With providedIn: &#x27;root&#x27;</td><td>By default</td></tr><tr><td>inject() function</td><td>Yes</td><td>Yes</td></tr><tr><td>Constructor-based DI</td><td>Yes</td><td>No</td></tr></table>

## TO-DO LIST WEB APP: SPA EDITION

• Today, we’llimplementthe good ol’ To-do List App as a modernSPA 

• Wewill use the REST backend developedback in Lecture 20 

• And add a nice Angular22 frontendon top of it 

## To-do List App: Angular Edition

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/14298858-0ebf-4422-93a0-d0b12b3ba59e/1e30ba4f20791c37b93a84683f8e5106fa8fd2d841d1b5ab7e3217da43581412.jpg)


Welcome to the To-do List App, now implemented as a sleek Single Page Application using Angular 17 and Tailwind CSS. The backend is the REST API we implemented using Express in Lecture 16. 

Web Technolgies Course, University of Naples Federico I 

Made with  by Luigi Libero Lucio Starace 

## TO-DO LIST WEB APP: SPA EDITION

• Duringtoday’s lecture, we’llcheck out the Angular To-do List SPA the teacher implemente 

• The source code is available in the course materials on Teams 

• In the remainder of these slides, we’llgo over some of the interestingparts for reference 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/14298858-0ebf-4422-93a0-d0b12b3ba59e/3f44065698d1616f22712e6d8d8ea502ef023bdc5def04d8381911f04de74cef.jpg)


## TO-DO LIST SPA: LIVE DEMO TIME

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-13/14298858-0ebf-4422-93a0-d0b12b3ba59e/25226132c0b4bdca321b132d2acae433825d52e7f53b38f602267ad845e8aea3.jpg)


## TO-DO LIST SPA: ROUTES

```typescript
/* Nothing much is going on here */
export const routes: Routes = [
    {
    path: "home", component: HomepageComponent,
    title: "To-do List Angular App"
    },
    {
    path: "login", component: LoginComponent,
    title: "Login | To-do List Angular App"
    },
    { /*some routes were omitted for the sake of brevity*/
    path: "todos", component: TodoPageComponent,
    title: "To-do List | To-do List Angular App",
    canActivate: [authGuard]
    },
    {
    path: "todos/:id", component: TodoDetailComponent,
    title: "To-do Detail | To-do List Angular App",
    canActivate: [authGuard]
    }
]; 
```

## TO-DO LIST SPA: AUTHGUARD

```javascript
export const authGuard: CanActivateFn = (route, state) => {
    const authService = inject(AuthService);
    const toaster = inject(ToastrService);
    const router = inject(Router);
    if (authService.isUserAuthenticated()){
    return true;
    } else {
    toaster.warning("Please, login to access this feature", "Unauthorized!");
    return router.parseUrl("/login"); //return a UrlTree
    }
}; 
```

## TO-DO LIST SPA: LOGIN COMPONENT

```javascript
export class LoginComponent {
    toaster = inject(ToastrService);
    router = inject(Router);
    revsService = inject(RestBackendService);
    authService = inject(AuthService);
    submitted = false;
    loginForm = new FormGroup({
    user: new FormControl('', [Validators.required]),
    pass: new FormControl('', [
    Validators.required,
    Validators.minLength(4),
    Validators.maxLength(16)])
    });
    handleLogin() {/* handles login submit */}
} 
```

## TO-DO LIST SPA: LOGIN COMPONENT

```javascript
handleLogin() {
    this.submitted = true;
    if(this.loginForm.invalid){
    this.toast.error("Invalid data!", "Oops! Invalid data!");
    } else {
    this.restService.login({
    usr: this.loginForm.value.user as string,
    pwd: this.loginForm.value.pass as string,
    }).subscribe({
    next: (token) => { this.authService.updateToken(token as string); },
    error: (err) => { this.toast.error("Invalid", "Oops! Invalid credentials");},
    complete: () => {
    this.toast.success(`Welcome`, `Welcome ${this.loginForm.value.user}!\);
    this.router.navigateByUrl("/todos");
    }
    })
    }
} 
```

Luigi Libero Lucio Starace, Ph.D. - University of Naples Federico II - Web Technologies Course - Lecture 22 - Implementing a SPAwith Angula 

## TO-DO LIST SPA: LOGIN TEMPLATE

• Interestingbit from the LoginComponenttemplate 

• Weconditionallyshow input errorsonlywhenneeded • Weuse the new Angular 17 control flow syntax @if! 

```txt
<label for="pass" class="classes-omitted">Password</label>
<input type="password" formControlName="pass" id="pass" class="omitted" required="">
@if(submitted && loginForm.controls.pass.errors){
    @if(loginForm.controls.pass.errors['requiredehler]
    <p class="form-error">Password is required.</p>
    }
    @if(loginForm.controls.pass.errors['minlengthehler]
    <p class="form-error">Password should contain at least 4 characters</p>
    }
} 
```

## TO-DO LIST SPA: AUTH SERVICE

```typescript
type AuthState = {
    user: string | null,
    token: string | null,
    isAuthenticated: boolean
}

@Injectable({
    providedIn: 'root'
})
export class AuthService {

    authState: WritableSignal<AuthState> = signal<AuthState>({
    user: this.getUser(),
    token: this.getToken(), //get token from localStorage, if there isAuthenticated: this.verifyToken(this.getToken()) //verify it's not expired }) 
```

## TO-DO LIST SPA: AUTH SERVICE

```typescript
@Injectable({
    providedIn: 'root'
})
export class AuthService {

//continues from the previous slide
user = computed(() => this.authState().user);
token = computed(() => this.authState().token);
isAuthenticated = computed(() => this.authState().isAuthenticated); 
```

## TO-DO LIST SPA: AUTH SERVICE

```javascript
@Injectable({ providedIn: 'root'})
export class AuthService {
    // continues from the previous slide
    constructor(){
    effect( () => { //we use an effect to keep data aligned with localStorage
    const token = this.authState().token;
    const user = this.authState().user;
    if(token !== null)
    localStorage.setItem("token", token);
    else
    localStorage.removeItem("token");
    if(user !== null)
    localStorage.setItem("user", user);
    else
    localStorage.removeItem("user");
    });
} 
```

## TO-DO LIST SPA: REST BACKEND SERVICE

```typescript
@Injectable( { providedIn: 'root' }) export class RestBackendService {
    url = "http://localhost:3000"
    constructor(private http: HttpClient) {}
    httpOptions = {
    headers: new HttpHeaders({
    'Content-Type': 'application/json'
    })
};
login(loginRequest: AuthRequest){
    const url = `${this.url}/auth`
    return this.http.post<string>(url, loginRequest, this.httpOptions);
}
//rest of the service omitted for the sake of brevity
} 
```

## TO-DO LIST SPA: AUTH INTERCEPTOR

```typescript
function authInterceptor(request: HttpRequest, next: HttpHandlerFn) {
    const authService = inject(AuthService);
    const token = authService.getToken();

    if (token) {
    // Clone the request and add the Authorization header with the token
    request = request.clone({
    setHeaders: {
    Authorization: 'Bearer' + token
    }
    });
    }

    return next(request); // Continue with subsequent interceptors, if any
} 
```

## TO-DO LIST SPA: TO-DO PAGE COMPONENT

```typescript
export class TodoPageComponent {
    createTodoSubmitted = false;
    revService = inject(RestBackendService);
    toaster = inject(ToastrService);
    router = inject(Router);
    todos: TodoItem[] = []; //array of TodoItems

    newTodoForm = new FormGroup({
    todo: new FormControl('', [Validators.required])
});

ngOnInit() { this.fetchTodos(); }
fetchTodos(){ /*...*/ }
handleTodoSubmit(){ /*...*/ }
handleDelete(id: number | undefined){ /*...*/ }
} 
```

## TO-DO LIST SPA: TO-DO TEMPLATE

• Interestingbit shownbelow 

• Note that<app-todo-item> is a separate component, taking care of displaying a single To-do Item in the lis 

• The TodoItemto show is passed as a propert 

• Note thatthe component can also emitdelete events 

```txt
<ul class="classes-omitted">
    @for(item of todos; track item.id){
    <app-todo-item [todoItem]=item (delete)="handleDelete($event)"/>
    } @empty {
    <li class="classes-omitted">No to-do items to show.</li>
    }
</ul> 
```

## THE TO-DO ITEM COMPONENT

```typescript
export class TodoItemComponent {
    @Input({ required: true}) todoItem: TodoItem;
    @Output() delete: EventEmitter<number | undefined> = new EventEmitter();
    editLink = "";
    restBackend = inject(RestBackendService);
    toaster = inject(ToastrService);

    ngOnInit(){ this.editLink = "/todos/" + this.todoItem?.id; }

    handleToggleDoneStatus(){ /*...*/ }
    handleDelete(){ /*...*/ }
} 
```