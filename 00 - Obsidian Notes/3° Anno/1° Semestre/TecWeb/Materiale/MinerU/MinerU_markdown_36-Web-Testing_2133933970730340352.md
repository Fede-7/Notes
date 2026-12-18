## A LOOK BACK ON SECURITY

## MODERN WEB APPLICATIONS IN CONTEXT

• Modernweb apps are more thanthe code wewrite 

Ourcode 

Third-party code 

Framework 

Runtime Environmen 

Operating System 

Hypervisor 

Hardware 

RCE in EJS template engine (GHSL-2021-021) 

Express.js open redirect (CVE-2024-29041) 

PHP RCE (CVE-2024-4577) NodeRCE (CVE-2024-27980) 

Linux Kernel’s ksmbd (CVE-2023-32247) 

HyperVRCE (CVE-2024-21407) 

Downfall(CVE-2022-40982) Meltdown and Spectre (CVE-2017-5754) 

## WEB APPLICATION SECURITY

Web app is only as safe as the weakest link in the stack 

• Pay attentionto security advisories 

• Use only trustedand maintainedthird-party libraries/framework 

• Make sure to keep everythingupdated 

• Disable everyservice that is not strictly needed 

• Enforce the principleof least privilege: everymoduleshould be able to access only the information that is strictly necessary for its purpose 

## WEB TESTING

Luigi Libero Lucio Starace, PhD 

luigiliberolucio.starace@unina. 

https://luistar.github.io; https://squids.unina.i 

https://www.docenti.unina.it/luigiliberolucio.stara 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/6f3af77f-d181-4abe-89d0-18c5fe93b283/7ec67ba98b37973a457f16dec572d61e643743ebf4414bf9ca891783eb98a47e.jpg)


## HIGH QUALITY WEB APPS

• Wehave learnedto design and implementmodern, secure web apps 

• One piece missing beforewe can actually deliverhigh qualityapps 

• Guess what? • Testing! 

• Testing is fundamentalto catch as many bugs as possible beforetheyreach production (wheretheycan cost quitea lot of $$$!) 

## Error500 InternalSever Error

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/6f3af77f-d181-4abe-89d0-18c5fe93b283/c6bd69ca5e27a21d89c1f447c9e27d27d5b1fce5c944ab6f8d03739e9535fe74.jpg)


## SOFTWARE VERIFICATION (REDUX)

Practices aimed at ensuring that a software satisfies a specification 

• Dynamic Verification(involves programexecution) 

• Software Testing 

• Static Verification(does not involve programexecution) 

• Code Review 

• Static Analysis (e.g.: Taint Analysis) 

• AutomatedVerification(model checking) 

• The goal is to catch defects or bugs beforethe product is released 

## SOFTWARE TESTING (REDUX)

• A software test is a sequence of actions designed to evaluate particular aspect or functionality of a softwar 

• The Software Under Testis often called SUT 

• A Test generally consists in: 

• Ensuring the required pre-conditions are fulfilled (Arrange phase) 

• Executing one or more actions (Act phase) 

• Checking that the SUT behaved as intended (Assert phase) 

## TESTING LEVELS (REDUX)

Testing can be performed at different level 

## • Unit testing

• Tests a single unit(e.g. a class, or a method) 

## • Integration testin

• Checking that different units work together as intend 

## • System testing

• Targets the system as a whole, against its specification 

## • End-to-End (E2E) testing

• Targets the SUT from the viewpoint of its intended end use 

## THE TESTING PYRAMID

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/6f3af77f-d181-4abe-89d0-18c5fe93b283/b236762afb49023c821135a1a2c8c5bd6901ca746d8cb0a108b2fffc5094c50d.jpg)


## WEB APPLICATION TESTING

Web Apps, like any software, should be properlytested to ensurehigh quality. Some peculiar challenges arise: 

• Whendoing Unit Testing, we needto deal with 

• Async code 

• Dependencieson externalservices 

• Whendoing End-to-End Testing, we needto deal with: 

• Fragility 

• Flakyness 

## UNIT TESTING ANGULAR APPS

## UNIT TESTING ANGULAR APPS

• Angular comes with all we needto test ourapps using Jasmine 

• By default, test code is writtenin spec (specification) files 

• Stub spec files are also generatedby default by the Angular CLI 

• Typically placed in the same directory as the component/service theytest 

• Widelyadoptednaming convention is to add «.spec» to the name of the tested component/servic 

app 

services 

calculator 

calculator.service.ts 

calculator.service.spec.ts 

## JASMINE SPEC FILES

```typescript
import { TestBed } from '@angular/core/testing';
import { CalculatorService } from './calculator.service';

describe('CalculatorService', () => {
    let service: CalculatorService;

    beforeEach(() => {
    TestBed.configureTestingModule({});
    service = TestBed.inject(CalculatorService);
    });

    it('should be created', () => { expect(service).toBeTruthy();});

    it('should sum two positive numbers correctly', () => {
    expect(service.sum(42,58)).Equal(100);
    });
}); 
```

Luigi Libero Lucio Starace, Ph.D. - University of Naples Federico II - Web Technologies Course - Lecture 36 - Web Testing 

## UNIT TESTING ANGULAR APPS

• The commandng test builds the application, and launches the Karma Test Runne 

• Karma picks up any spec file and runs it 

• Karma also produces a test executionreport 

Chrome is being controlled by automated test software. 

## Karma v 6.4.2 - DEBUG connected; test: complete;

Jasmine 

4 specs, 0 failures 

finished in 0.017s 

CalculatorService 

• should be created 

• should sum two negative numbers correctly 

## TESTING SERVICES

```typescript
import { TestBed } from '@angular/core/testing';
import { AuthService } from './auth.service';

describe('AuthService', () => {
    let service: AuthService;
    beforeEach(() => { service = TestBed.inject(AuthService);});

    it('should detect malformed tokens', () => {
    let malformed = "malformed";
    expect(service.verifyToken(malformed)).toBe(false);
    });

    it('should detect expired tokens', () => {
    let expired = "eyJhbGci0...c9-p0"; //expired on 2000/01/01
    expect(service.verifyToken(expired)).toBe(false);
    });
    //other tests omitted
} 
```

Luigi Libero Lucio Starace, Ph.D. - University of Naples Federico II - Web Technologies Course - Lecture 36 - Web Testing 

## TESTING AND DEPENDENCIES

• Typically, the services/componentswe test will dependon other services/component 

• For example, the RestBackend Service dependson HttpClient 

• The TodoPage Componentdependson the RestBackend Service 

• In these scenarios, unit testing becomes a little more challenging 

• Suppose TodoPage Componentis notshowing the expectedTo-dos • Is it because of a bug in the TodoPage Component? 

• Is it because of a bug in the RestBackend Service? 

• Is it because of a bug in the externalREST Backend? 

• Or a combinationof all the above? 

## TESTING AND DEPENDENCIES

• This issue goes far beyondfault localization challenges 

• In manycases , we may not wantto use real production code units duringtests 

• Think of a TemperatureServicethatreturnsthe currenttemperature i Naples by invokingsome externalREST API. 

• Whatif we wantto test whathappensin our component whenthe temperature goes belowzero? 

• Do we wait for a few years and runthe test as soon as we get an exceptionally cold day? 

## TESTING IN ISOLATION

• Good unit tests should test a code unit in isolation • The outcomeshould notdependon externalcode units 

• How can achieve this whenourcode units have dependecies? 

• The solution is to use Test Doubles 

• Test Doubles are replacementsfor production objects thatare typically used in tests 

• Instead of using the real TemperatureService, se use a TemperatureServiceDoublewhichalways returna $- 4 2 ^ { \circ } C$ temperature! 

## TESTING AND DEPENDENCY INJECTION

• The DependencyInjection mechanismis a precious support whenwe wantto use Test Doubles 

• Duringtests, we can configurethe injectorto resolve dependencies using Test Doublesinstead of the real deal! 

• Writing Test Doubles from scratch still takes a good deal of effort • Lots of boilerplatecode to write 

• Luckily, testing frameworks can support us in creating Doubles 

• Jasmine, for example, supports the concept of Spies 

• A Spy is a test double thatcan «mock» any function 

## JASMINE SPIES

```javascript
let todos = [{id: 1, todo: "foo"}, {id: 2, todo: "bar"}]; restBackendSpy = jasmine.createSpyObj('RestBackendService', ['getTodos']); restBackendSpy.getTodos.and returnedValue(of(todos)); 
```

The code above: 

• Creates RestBackendService Spy, mocking its getTodos() method 

• Configures the Spy to always returnan Observableof a given list of two To-do Items everytime the getTodos() methodis invoked 

• If we use the Spy in place of the real RestBackendService, our test will not dependon the Service, noron the (external) REST API! 

## TESTING THE TO-DO PAGE COMPONENT

```typescript
it('should properly fetch to-do items', () => {
    let todos = [{id: 1, todo: "foo"}, {id: 2, todo: "bar"}];
    restBackendSpy = jasmine.createSpyObj('RestBackendService', ['getTodos']);
    restBackendSpy.getTodos.and returnedValue(of(todos));
    component.restService = restBackendSpy;

    component.fetchTodos();
    fixture.detectChanges();

    expect(component BernardLong).equal(2);
    const element: DebugElement = fixture.debugElement; // get <app-todo-page> elem
    const list = element.query(By.css('ul'));
    const content = list.nativeElement.textContent;
    expect(content).toContain('foo');
    expect(content).toContain('bar');
}) 
```

## COMPUTING CODE COVERAGE

• Wecan also easily compute code coverage metrics • A possible indicatorof how«well» we tested the app 

@luigi ➜ D/O/T/W/2/e/2/angular-todo-list $ ng test --no-watch --code-coverage Browser application bundle generation complete. 

Chrome 121.0.0.0 (Windows 10): Executed 18 of 18 SUCCESS TOTAL: 18 SUCCESS 

Statements 45.45% ( 75/165 Branches 21.21% ( 7/33 Functions 43.39% ( 23/53 Lines 42.58% ( 66/155 

@luigi ➜ D/O/T/W/2/e/2/angular-todo-list $ 

## COMPUTING CODE COVERAGE

• An HTML coverage report is generatedin the /coverage directory 

• Wecan also inspect each file separately and see whichlines of code were coveredby tests 

<table><tr><td colspan="10">All files</td></tr><tr><td colspan="10">45.45% Statements 75/165 21.21% Branches 7/33 43.39% Functions 23/53 42.58% Lines 66/155</td></tr><tr><td colspan="10">Press n or j to go to the next uncovered block, b, p or k for the previous block.</td></tr><tr><td colspan="10">Filter:</td></tr><tr><td>File ▲</td><td>Statements ▼</td><td>Branches ▼</td><td>Functions ▼</td><td>Lines ▼</td><td>100%</td><td>100%</td><td>100%</td><td>100%</td><td>1/1</td></tr><tr><td>app</td><td></td><td>100%</td><td>2/2</td><td>100%</td><td>0/0</td><td>100%</td><td>0/0</td><td>100%</td><td>1/1</td></tr><tr><td>app/_guards/auth</td><td></td><td>12.5%</td><td>1/8</td><td>0%</td><td>0/2</td><td>0%</td><td>0/1</td><td>12.5%</td><td>1/8</td></tr><tr><td>app/_interceptors/auth</td><td></td><td>0%</td><td>0/5</td><td>0%</td><td>0/1</td><td>0%</td><td>0/1</td><td>0%</td><td>0/5</td></tr><tr><td>app/_services/auth</td><td></td><td>75.75%</td><td>25/33</td><td>55.55%</td><td>5/9</td><td>90.9%</td><td>10/11</td><td>73.33%</td><td>22/30</td></tr><tr><td>app/_services/rest-backend</td><td></td><td>20%</td><td>4/20</td><td>100%</td><td>0/0</td><td>12.5%</td><td>1/8</td><td>20%</td><td>4/20</td></tr><tr><td>app/footer</td><td></td><td>100%</td><td>2/2</td><td>100%</td><td>0/0</td><td>100%</td><td>0/0</td><td>100%</td><td>1/1</td></tr><tr><td>app/login</td><td></td><td>100%</td><td>16/16</td><td>100%</td><td>2/2</td><td>100%</td><td>5/5</td><td>100%</td><td>15/15</td></tr><tr><td>app/navbar</td><td></td><td>62.5%</td><td>5/8</td><td>100%</td><td>0/0</td><td>25%</td><td>1/4</td><td>57.14%</td><td>4/7</td></tr><tr><td>app/navbar/dark-mode-toggle</td><td></td><td>8.69%</td><td>2/23</td><td>0%</td><td>0/11</td><td>0%</td><td>0/2</td><td>4.54%</td><td>1/22</td></tr><tr><td>app/todo-page</td><td></td><td>40%</td><td>12/30</td><td>0%</td><td>0/4</td><td>36.36%</td><td>4/11</td><td>39.28%</td><td>11/28</td></tr><tr><td>app/todo-page/todo-item</td><td></td><td>33.33%</td><td>6/18</td><td>0%</td><td>0/4</td><td>20%</td><td>2/10</td><td>33.33%</td><td>6/18</td></tr></table>

## LIVE DEMO TIME

• Let’s check out some Angular Unit tests 

• You’ll find these tests in the To-do List Angular SPA you downloadedfor Lecture #22 

• You’ll see that there’smore to Uni Testing and Spies 

E.g.: testing behaviourw.r.t. dependeciesand notonly side effects! But that’s a topic for othercourses 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/6f3af77f-d181-4abe-89d0-18c5fe93b283/311f777b998bbcc10915be5e915c61a328e68d161c628cde3c372228c5e606ca.jpg)


![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/6f3af77f-d181-4abe-89d0-18c5fe93b283/a751fe662d227b8339664ea74eab238e3c28d10fa915aa2f337824bcbf86717c.jpg)


## END-TO-END TESTING

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/6f3af77f-d181-4abe-89d0-18c5fe93b283/f044b33ee73a077c148fab8a0661bff3e6a76fdbfed5bb1ac6f819785a401c0f.jpg)


## END-TO-END (E2E) TESTING

## Goal:

• Test the system as a whole 

• From the point of viewof its intended end users 

• Each test replicates a realistic usage flow 

• Interacting with the external interfaces of the system • As end-users do! 

## E2E TESTING: REST APIs

When the web app is a REST AP 

• REST endpoints are the externa interface 

• End users are other programs sendin HTTP requests 

• E2E tests should send HTTP requests and check that the responses ar correct according to specification 

<table><tr><td colspan="3">REST API</td></tr><tr><td>Url</td><td>Method</td><td>Description</td></tr><tr><td>/todos</td><td>GET</td><td>Get all To-dos</td></tr><tr><td>/todos/:id</td><td>GET</td><td>Get To-do by ID</td></tr><tr><td>/todos</td><td>POST</td><td>Save To-do</td></tr><tr><td>/todos/:id</td><td>PUT</td><td>Update To-do by ID</td></tr><tr><td>/todos/:id</td><td>DELETE</td><td>Delete To-do by ID</td></tr><tr><td>/auth</td><td>POST</td><td>Login request</td></tr><tr><td>/signup</td><td>POST</td><td>Create new user</td></tr></table>

## E2E TESTING: WEB APPLICATIONS

When the web app is traditional web app a SPA 

• Web pages are the external interface 

• End users are humans using a we browser 

• E2E tests should interact with the we pages, and check that they chang correctly as a result of the interaction 

## • We will refer to this kind of tests as E2E web tests

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/6f3af77f-d181-4abe-89d0-18c5fe93b283/ebfdb9fc4b53016f75b2cd7a4e097b9928a672fa47c1990d976cd4475e673d33.jpg)


## E2E REST API TESTS: EXAMPLES

Step Description– Scenario: Successful login 

1 Send a POST HTTP requestto /auth with payload {usr: "gerry", pwd: "sussman"} 

2 Check thatthe response has status code 200 OK 

3 Check thatthe returnedvalue is a JSON of type{token: string} 

4 Check that response.tokenis a valid JWT token 

## Step Description– Scenario: User inserts a new to-do item

1 Send a POST HTTP requestto /auth with payload {usr: "gerry", pwd: "sussman"} 

2 Check thatresponse has status 200 OK, thenextract and save the token in response body 

3 Send a POST HTTP requestto /todos with payload {todo: "foobar", done: false} and authorization headerset to «Bearer <TOKEN>», where<TOKEN> is the value extractedin Step 2 

4 Check thatthe response has status 200 OK 

5 Check thatthe response body contains a JSON with properties{todo: "foobar", done: false} 

## E2E WEB TESTS: EXAMPLES

Step Description– Scenario: Successful login 

1 Visit login page 

2 Insert «gerry» in the username field 

3 Insert «sussman» in the password field 

4 Click on the «Login» button 

5 Check thatuser is redirectedto homepage 

6 Check that the navbarcontains «Hi, Gerry» 

## Step Description– Scenario: User inserts a new to-do item

1 Visit todos page 

2 Insert «example» in the to-do input field 

3 Click on the «Save to-do» button 

Check thatthe «example» to-do item has beenaddedto the list 

## KEY STEPS IN E2E WEB TESTING

Whether it is done manually or in an automated fashion, E2E test basically follows the pseudocode listed hereafte 

```python
execute(test suite):
    foreach test scenario in test suite:
    foreach step in test scenario:
    select the element to interact with (button, text field, ...)
    interact with it (click, fill, check some property holds, ...) 
```

## MANUAL AND AUTOMATED E2E TESTING

E2E Testing can be donemanually, or be automate 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/6f3af77f-d181-4abe-89d0-18c5fe93b283/25ed5b3c9e72d55e4c3b40cc5d5d65239760d3425477f27a5ce420de67559476.jpg)


Manual E2E Testing 

Human testers are given a script with a detailedlist of steps to follow. to replicate user scenarios 

They follow and replicate the scrip step by step, reporting any issue 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/6f3af77f-d181-4abe-89d0-18c5fe93b283/ba1fe91234df2aa24a0a123137722e35a4dc9d5225d5f09a28d0f3fc8bb897d9.jpg)


Automated 

• Testers developtest software (test suites) that can automatically simulate user scenarios 

Test suites can be re-executed multiple times 

## E2E TESTS: MANUAL V

• No programming knowledg required 

• Time-consuming, tedious, and error-proneactivity 

• Does notscale well… 

• Repeatfor each new release of th app 

• Repeaton all major browsers 

## S AUTOMATED

• Repeaton differentdevices 

Programming and testin knowledge required 

Higher initial costs, but the tests can be re-executedmultiple time with little additionaleffort 

Test code needs maintainance (i.e., to be updatedas the web app evolves) 

• Tests may be flaky and/or fragile 

## AUTOMATED E2E WEB TESTS

• AutomatedE2E web tests are basically test code thatleverages dedicatedlibraries to remotelycontrol a web browse 

• Navigate to URLs 

• Locate and interactwith web page elements 

• Thanks to these libraries, E2E test code can simulate user interactions with a web ap 

• These libraries can be useful not only for testing, but also for othertasks! 

• Scraping (extracting data from web sites) 

• Crawling(navigating web sites) 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/6f3af77f-d181-4abe-89d0-18c5fe93b283/98d1682d9fb2881f9c02118f77ef0552b5463c1895fd24a41db9742bd6545238.jpg)


## SELECTING WEB PAGE ELEMENTS

Selecting (locating) elementswith which to interactis a crucial part of E2E web testing. Three main approaches (locator strategies) exist: 

## • Absolute coordinates

• Identifyelementsbased on screen coordinates 

• click(200, 300); //click at coordinates200,300 

## • Visual-based locators

• Identifyelems based on theirappearence, using image-matching algorithms 

• click( ); //click on the elementmatching the providedimage 

## • Layout-based locators

• Identifyelementsbased on layout properties(e.g.: use CSS selectors!) 

• click(".item button.buy"); //click on the button.buycontainedin a .item 

## VISUAL WEB TEST SELECTORS

## • Tools like SikuliX allow users to writeE2E tests using visual locators

## • Live demo time!

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/6f3af77f-d181-4abe-89d0-18c5fe93b283/c38fa19c0d537ae5b21dca5dca496029c31ab40b37e86b5ce12f92a12b978201.jpg)


## E2E WEB TESTING CHALLENGES

Two key challenges arise whendoing E2E web testing 

• Fragility 

• Flakiness 

## E2E WEB TEST FRAGILITY

• E2E web tests are often fragile w.r.t. web app evolution 

• Even minor changes to the web app or test environmentcan break locators 

• As a result, tests become unableto interactwith the correct elements 

• Time-consuming maintenanceis requiredto repairbrokenlocators 

click(100, 200); 

This locator breaks in v. 1.1! The absolutecoordinatesdo not correspondto the login button anymore! 

username 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/6f3af77f-d181-4abe-89d0-18c5fe93b283/1cd9f9abce9fa9e1962d1369a6ac36c6db1d7197ee2bb971c17d0f55af0db735.jpg)



Web App v. 1.0


![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/6f3af77f-d181-4abe-89d0-18c5fe93b283/c80932844f00ea13510608483c93d6e2e3bbb612066e0a5531cf7351ffab9716.jpg)



Web App v. 1.


## E2E WEB TEST FRAGILITY

## • E2E web tests are often fragile w.r.t. web app evolution

• Even minor changes to the web app or test environmentcan break locators 

• As a result, tests become unableto interactwith the correct elements 

• Time-consuming maintenanceis requiredto repairbrokenlocators 

click( 

Login 

); 

This locator breaks in v. 1.1! The specified image no longer matches the appearanceof the login button! 

username 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/6f3af77f-d181-4abe-89d0-18c5fe93b283/4bef7924639dd6306ceb4c420ea22abaa396371f6f0ebed42cd0dd792fd1150e.jpg)


password 

Login 

username 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/6f3af77f-d181-4abe-89d0-18c5fe93b283/5918636995e746bece5ae10be6965a48acc341af24f2f366ac389a0c1c855d9b.jpg)


password 

Web App v. 1.0 

Web App v. 1. 

## E2E WEB TEST FRAGILITY

• E2E web tests are often fragile w.r.t. web app evolution 

• Even minor changes to the web app or test environmentcan break locators 

• As a result, tests become unableto interactwith the correct elements 

• Time-consuming maintenanceis requiredto repairbrokenlocators 

```javascript
click(".form button:first-of-type"); 
```

This locator breaks in v. 1.1! A new buttonis addedin .form beforethe login button. The test will incorrectlyclick on the new button! 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/6f3af77f-d181-4abe-89d0-18c5fe93b283/1f14fa41c70fdc5e549f03912f06a438ea37ffd2fc8ffc4e9b2ea775f9cdadc1.jpg)


![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/6f3af77f-d181-4abe-89d0-18c5fe93b283/729dfab44ee1edce7b0b41958289e5b7424be33cf6e4773c59cbf620e947ffa1.jpg)



Web App v. 1.


## LOCATOR STRATEGIES AND FRAGILITY

• Good locators should be not too generic and not too specific • If too generic, theymight easily select a differentelementthanintended 

• If too specific, evenminor changes might break them 

• Experience goes a long way in designing robustlocators! 

• Coordinate-based locators are the most fragile 

• Visual-based locators are robust to layout changes, but fragile w.r.t. changes to the appearenceof elements 

• Layout-based locators are robust w.r.t. purelyvisual changes, but more fragile w.r.t. layout changes 

• Layout-based locators are the most used in practice 

## E2E WEB TEST FLAKINESS

• E2E web tests have a tendency to be flaky, i.e., behave inconsistentl 

• The same test may pass or fail intermittently under identical conditio (i.e., no change to the web app or to the tes 

• This unpredictability is often caused by the non-determinism related t loading times or fetching dat 

• Some times, for example, an external resource takes longer to return the d that needs to be visualize 

• As a consequence, tests might try to access elements which have not bee rendered yet, resulting in errors (element not fou 

• Flakiness can be mitigated by using appropriate waiting strategie 

## E2E TEST ISOLATION

## • E2E web tests should runin isolation

• No failure carry-over (one failing test does not affect subsequenttests) 

• Test executionorderdoes notmatter(tests can be executedin parallel) 

• Each test can be executedindependently(easier to debug) 

• E2E isolation can be achievedin twoways: 

• Start from scratch. Each test runs in a brand-new, clean environmen 

• Clean-up betweentests. Make sure the clean and reset the environmen betweentests 

## E2E WEB TESTING TOOLS

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/6f3af77f-d181-4abe-89d0-18c5fe93b283/5d87a781b8a074530901d52f747c0ef6667076d5377923552becd86d4962b362.jpg)


Selenium 

• Since 2009 

• Cross-browser 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/6f3af77f-d181-4abe-89d0-18c5fe93b283/785da931fcdc4ae042f4816cc64ad55c5bd2dd4ede7d07785166e16d98d9aa90.jpg)


## Cypress

• Since 2014 

• Cross-browser 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/6f3af77f-d181-4abe-89d0-18c5fe93b283/b0e49222557e8b9fb46ee0e73f09595534dfe8828141f9ad00f7f13950335905.jpg)


## Puppeteer

• By Google 

• Since 2017 

• Chrome-oriented. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/6f3af77f-d181-4abe-89d0-18c5fe93b283/59335dda59dfddedf1a291111c9ac117f9993705dfcbaf063bc9d62bac347455.jpg)


## Playwright

• By Microsoft 

• Since 2020 

• Cross-browser 

## PLAYWRIGHT

• Open-source browser automationand testing framewor 

• Developedby Microsoft, first released on 31 January 2020 

• Cross-browser, cross-platform 

• Event-driven, Async approach 

• Writtenin TypeScript 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/6f3af77f-d181-4abe-89d0-18c5fe93b283/9ace1a635c51f05db0fad59efccb3e31c97a381f933107c4a6b278ee96b719b7.jpg)


• APIs available in TypeScript, JavaScript, C#, Java, Python 

• More popularthanSelenium, Puppeteerand Cypress, with higher interestand retentionrates (State of JS 2025) 

## INSTALLING PLAYWRIGHT

Several ways to get started(see docs). Most common one is: 

@luigi ➜ D/O/T/W/2/e/2/playwright-example $ npm init playwright@latest Need to install the following packages: create-playwright@1.17.131 Ok to proceed? (y) y Getting started with writing end-to-end tests with Playwright: Initializing project in √ Do you want to use TypeScript or JavaScript? · TypeScript √ Where to put your end-to-end tests? · tests √ Add a GitHub Actions workflow? (y/N) · false √ Install Playwright browsers? (Y/n) · true Initializing NPM project (npm init -y)... Happy hacking! @luigi ➜ D/O/T/W/2/e/2/playwright-example $ 

## OUR FIRST PLAYWRIGHT TEST

• In this course, we’lluse TypeScript to writePlaywrighttests 

• Tests are definedusing the test() function 

• Takes as input a title, and an async test functioncontaining test code 

• PlaywrightprovidesAPIs to remotelycontrolweb browsers, locate elementsin web pages, and interactwith them 

```typescript
import { test, expect } from '@playwright/test';
test('has title', async({ page }) => {
    await page.goto('https://playwright.dev/');
    // Expect the page has a title matching a substring.
    await expect(page).toHaveTitle(/Playwright/);
}); 
```

## PRE-DEFINED PLAYWRIGHT TEST

```typescript
import { test, expect } from '@playwright/test';

test('has title', async({ page }) => {
    await page.goto('https://playwright.dev/');
    // Expect the page has a title matching a substring.
    await expect(page).toHaveTitle(/Playwright/);
});

test('get started link', async({ page }) => {
    await page.goto('https://playwright.dev/');
    // Click the get started link.
    await page.getByRole('link', { name: 'Get started' }).click();
    // Expects page to have a heading with the name of Installation.
    await expect(page.getByRole('heading', { name: 'Installation' })).itoVisible( );
}); 
```

## RUNNING PLAYWRIGHT TESTS

## @luigi ➜ playwright-example $ npx playwright test Running 6 tests using 6 workers 6 passed (7.1s) @luigi ➜ playwright-example $ npx playwright show-report Serving HTML report at http://localhost:9323.

<table><tr><td colspan="6">example.spec.ts</td></tr><tr><td colspan="4">has title chromium example.spec.ts:3</td><td colspan="2">4.7s</td></tr><tr><td colspan="4">get started link chromium example.spec.ts:10</td><td colspan="2">4.9s</td></tr><tr><td colspan="4">has title firefox example.spec.ts:3</td><td colspan="2">1.7s</td></tr><tr><td colspan="4">get started link firefox example.spec.ts:10</td><td colspan="2">2.2s</td></tr><tr><td colspan="4">has title webkit example.spec.ts:3</td><td colspan="2">1.4s</td></tr><tr><td colspan="4">get started link webkit example.spec.ts:10</td><td colspan="2">2.0s</td></tr></table>

## • By default, tests are executedon

hromiu (Blink engine)chromium 

Firefox (Gecko engine)firefox 

ebkit (engineused by Safari and Apple devices)webkit 

• Playwrightcan also emulate tablet and mobil browsers (Chrome and Safari) 

• Platforms on whichtests are executedcan be configuredin the playwright.config.tsfile 

## PLAYWRIGHT: TEST ISOLATION

## • Playwrightachieves isolation by starting from scratch

• Tests are executedin a clean environment, not influencedby earliertests 

• This means thateach test runs in a brand-new browser environment, with its ownlocalStorage, sessionStorage, cookies, … 

• This is achieved by using a new BrowserContextfor each test (you can thinkof a new BrowserContextas an incognito-like profile) 

## PLAYWRIGHT: ENVIRONMENT AND FIXTURES

• The environmentfor each test is definedusing Test Fixtures 

• Tipically, Playwrightcreates a new BrowserContextfor each test, and providesa default Page in thatcontext 

• Think of a Page as an abstractionof a tab in a brand-new browse 

• The {page} argument passed to the test function tells Playwright t setup the Page fixture (e.g.: create a new BrowserContextand a Page in that context) 

```typescript
test('has title', async({page}) => {
    await page.goto('https://playwright.dev/');
    // Expect the page has a title matching a substring.
    await expect(page).toHaveTitle(/Playwright/);
}); 
```

Luigi Libero Lucio Starace, Ph.D. - University of Naples Federico II - Web Technologies Course - Lecture 36 - Web Testing 

## WRITING E2E TESTS WITH PLAYWRIGHT

Three key parts are crucial in writing automatedE2E tests 

• Locating elements 

• Performingactions 

• Asserting state against expectations 

## PLAYWRIGHT: LOCATING ELEMENTS

## Playwrightsupports differentways to locate elements: docs

```go
page.getByText(); // locate by text content.
page.getByLabel(); // locate a form control by associated label's text.
page.getByPlaceholder(); // locate an input by placeholder.
page.getByAltText(); // locate an element, usually image, by its text alt.
page.getByTitle(); // locate an element by its title attribute.
page.getBydfd(); // locate an element based on its data-testid 
```

## It is also possible to use CSS and XPATH locators

```txt
page.locator("#foo ul [data-foo]") page.locator "//[@id='foo']/ul Winter noting[@data-foo]") 
```

## PERFORMING ACTIONS

Once the intendedelementhas beenlocated, it is possible to programmaticallyinteractwith it 

• It suffices to invokethe adequatemethodon the located element 

```javascript
page.locator("#input").clear();
page.locator("#input").fill("Foo");
page.locator("#input").press("Tab");
page.locator("#checkbox").check();
page.locator("#select-course").selectOption("web technologies");
page.locator("#button").click();
page.locator("#button").dblclick(); 
```

## ASSERTING STATE

Once the intendedelementhas beenlocated, it is also possible to performtest assertions on thatelemen 

• To make assertions, call expect(value or locator)and thena matcher reflectingthe assertion you wantto make 

• Check out the docs for a complete referenceon test assertions 

```javascript
expect(page.locator("#foo")).toBeDefined();
expect(page.locator("#foo")).toBeDisabled();
expect(page.locator("#foo")).toBeEmpty();
expect(page.locator("#foo")).toContainText("foo");
expect(page.locator("#foo")).toHaveClass("bar");
expect(page.locator("#foo")).toBeVisible();
expect(page.locator("#foo")).toBeInViewport(); 
```

## CAPTURE AND REPLAY

• Writing tests by hand is a time consuming task 

• Capture and Replay(C&R) approaches allow to automaticallygenerate E2E test code by «recording» (capturing) user interactions 

• C&R allows testers to easily create re-executableE2E tests by simply interactingwith the web ap 

• Being generatedautomatically, C&R test code may be suboptimalw.r.t. fragility or flakiness 

• Wemay use it as a starting point nonetheless! 

• Playwrightsupports C&R (throughits Test Generatorfeature), so let’s see it in action! 

## PLAYWRIGHT TEST GENERATOR

• The easiest way to get started is to use the VS Code Playwright extension 

• In the Testing tab, under the Playwrighttab, we can select «Record new» 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-18/6f3af77f-d181-4abe-89d0-18c5fe93b283/539a4437930d9fb4e370cce31a24740115262b579b6186dc425609acb9bc2d51.jpg)


## PLAYWRIGHT TEST GENERATOR

• After starting the recording process, a browser window will appear 

• Wejust have to interactwith the browser as an end-user 

• Playwrightwill captureall ourinteractions, generatingthe code necessary to replicate them 

• Built-in heuristics are used to determine the best locators 

```javascript
test('should login with correct credentials', async ( { page }) => {
    await page.goto('http://localhost:4200/home');
    await page.getByRole('link', { name: 'Login' }).click();
    await page.getByPlaceholder('Your username').fill('luigi');
    await page.getByPlaceholder('......').fill('luigi');
    await page.getByRole('button', { name: 'Sign in' }).click();
    await expect(page.locator('#navbar-default')).toContainText('Welcome, luigi');
}); 
```

## REFERENCES

## • Angular Testing

https://angular.dev/guide/testi 

Relevantparts: Overview, Basics of testing components, Component Testing Scenarios, Testing services, Code coverage 

## • PlaywrightDocs

https://playwright.dev/docs/in 

Relevantparts: Gettingstarted, Guides > Best practices 