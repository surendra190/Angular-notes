# Angular Change Detection -- Full Chat Transcript

This document contains the conversation in this chat about Angular
Change Detection, OnPush component-tree checking, Signals, scheduling,
and practical examples.

------------------------------------------------------------------------

## User -- Question 1

Angular change detection ko example wise samjao step by step like
default me kese component checking hoti hai,then on push kese hoti
hai,than mark for check or detect change me kese hoti hai means mannual
and signal me kese hoti hai,signal type and use case ka example bhi
batao

------------------------------------------------------------------------

## Assistant -- Answer 1

Angular Change Detection को हम बिल्कुल practical तरीके से समझेंगे, जैसे आप किसी
real Angular enterprise application में काम कर रहे हों।

मैं इसे 5 हिस्सों में समझाऊँगा:

1.  Default Change Detection -- Angular कब और कैसे components check करता
    है?
2.  OnPush Change Detection -- कौन-सी condition में component दोबारा check
    होता है?
3.  `markForCheck()` vs `detectChanges()` -- Manual change detection में
    अंतर।
4.  Signals -- Signal-based change detection कैसे काम करता है?
5.  Signal types और real-world use cases -- `signal`, `computed`,
    `effect`, `input`, `output`, `linkedSignal`, आदि।

### 1. पहले समझिए Change Detection क्या है?

मान लीजिए आपकी Angular application की component hierarchy है:

``` text
AppComponent
├── HeaderComponent
└── DashboardComponent
    └── UserComponent
```

मान लीजिए `DashboardComponent` में एक button है और आप count increment करते
हैं:

``` typescript
count = 0;

increment() {
  this.count++;
}
```

``` html
<h2>{{ count }}</h2>
<button (click)="increment()">Increment</button>
```

Angular को पता लगाना होता है कि `count` बदल गया है और HTML में नया value
दिखाना है। इसी प्रक्रिया को Change Detection कहते हैं।

**Important:** Change Detection का मतलब हर बार सभी components को DOM में
दोबारा बनाना नहीं है। Angular bindings check करता है और जरूरत होने पर DOM
update करता है।

### 2. Default Change Detection

Angular में default strategy को `ChangeDetectionStrategy.Default` कहते हैं।
इसे `Eager` strategy भी कहा जाता है।

#### Step-by-step execution

मान लीजिए तीन components हैं:

-   AppComponent
-   HeaderComponent
-   DashboardComponent

जब आप Dashboard में button click करते हैं:

1.  Button click होता है।
2.  Angular event handling के बाद change detection cycle schedule/run
    करता है।
3.  Angular root component से component tree traverse करता है।
4.  Default strategy वाले components की bindings check होती हैं।
5.  जहाँ value बदली है, वहाँ DOM update होता है।

Example:

``` typescript
// app.component.ts
@Component({
  selector: 'app-root',
  template: `
    <h1>App Component</h1>
    <app-header />
    <app-dashboard />
  `
})
export class AppComponent {
  constructor() {
    console.log('App checked');
  }
}
```

``` typescript
// header.component.ts
@Component({
  selector: 'app-header',
  template: `<h2>Header Component</h2>`
})
export class HeaderComponent {
  constructor() {
    console.log('Header created');
  }

  ngDoCheck() {
    console.log('Header checked');
  }
}
```

``` typescript
// dashboard.component.ts
@Component({
  selector: 'app-dashboard',
  template: `
    <h2>Count: {{ count }}</h2>
    <button (click)="count = count + 1">Increment</button>
  `
})
export class DashboardComponent {
  count = 0;

  ngDoCheck() {
    console.log('Dashboard checked');
  }
}
```

जब button click होगा, Default strategy में eligible component tree की
bindings check होंगी, जिसमें Header भी शामिल है, भले ही उसका data नहीं बदला
हो।

ध्यान दें: Constructor component creation पर चलता है, हर change detection पर
नहीं। Checking समझने के लिए `ngDoCheck()` उपयोगी है।

#### Default का drawback

अगर आपकी application में 100 components हैं और आप केवल एक component में छोटी-सी
value change करते हैं, तो Angular को काफी components की bindings check करनी
पड़ सकती हैं। इसीलिए OnPush उपयोगी है।

### 3. OnPush Change Detection

OnPush का मतलब है कि Angular component को हर सामान्य change detection
cycle में automatically check नहीं करेगा।

Angular मुख्यतः इन परिस्थितियों में OnPush component को check करता है:

1.  Component को नया input मिलता है (Angular input binding में नया
    value/reference)।
2.  Component के अंदर event होता है।
3.  Component या उसके descendant में Angular द्वारा पहचाना गया event होता है।
4.  Component को `markForCheck()` से dirty mark किया जाता है।
5.  Component template में read किया गया Signal बदलता है।

#### Example: Parent और Child

Parent component:

``` typescript
@Component({
  selector: 'app-parent',
  template: `
    <button (click)="changeName()">
      Change Name
    </button>

    <app-child [user]="user" />
  `
})
export class ParentComponent {
  user = { name: 'Rahul' };

  changeName() {
    this.user = { name: 'Amit' };
  }
}
```

Child component:

``` typescript
@Component({
  selector: 'app-child',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <h2>{{ user.name }}</h2>
  `
})
export class ChildComponent {
  @Input() user!: { name: string };
}
```

#### Step-by-step

Initial state: Child input `Rahul`.

Button click:

``` typescript
this.user = { name: 'Amit' };
```

एक नया object reference बनता है। Angular को Child के input में नया reference
मिलता है और Child check होता है।

#### Object mutation vs new reference

Case A -- Object mutate करना:

``` typescript
changeName() {
  this.user.name = 'Amit';
}
```

इसमें object reference वही रहता है। अगर Parent Default strategy है और Parent
के template से Child का input binding evaluate होता है, तो Angular को वही
object reference मिलेगा। Child OnPush होने के कारण उसे केवल इस mutation के
आधार पर check नहीं किया जाएगा। इसलिए UI में पुराना नाम दिख सकता है।

Case B -- नया object बनाना:

``` typescript
changeName() {
  this.user = { ...this.user, name: 'Amit' };
}
```

अब नया reference बनता है। Angular को Child के input में नया reference मिलता
है और Child check होता है।

**Interview point:** OnPush का मतलब यह नहीं कि component कभी check नहीं
होगा। इसका मतलब है कि Angular उसे controlled conditions में check करेगा।

### 4. markForCheck() vs detectChanges()

ये दोनों methods `ChangeDetectorRef` से मिलते हैं, लेकिन इनका behaviour अलग है।

``` typescript
import {
  ChangeDetectorRef,
  ChangeDetectionStrategy,
  Component
} from '@angular/core';
```

#### A. markForCheck()

इसका मतलब है: Angular, इस component को अगली change detection cycle में
check करना।

यह खुद तुरंत change detection execute नहीं करता।

``` typescript
@Component({
  selector: 'app-counter',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <h2>Count: {{ count }}</h2>
    <button (click)="increment()">Increment</button>
  `
})
export class CounterComponent {
  count = 0;

  constructor(private cdr: ChangeDetectorRef) {}

  increment() {
    this.count++;
    this.cdr.markForCheck();
  }
}
```

Execution flow:

1.  Count = 0 है।
2.  Button click हुआ।
3.  Count = 1 हो गया।
4.  `markForCheck()` ने component को dirty mark किया।
5.  अगली Angular change detection cycle में component check हुआ।
6.  UI में Count = 1 दिखा।

Real-world use case: `setInterval()` या किसी ऐसे third-party callback से
data आ रहा है जो Angular के normal change detection flow से बाहर है।

``` typescript
ngOnInit() {
  setInterval(() => {
    this.count++;
    this.cdr.markForCheck();
  }, 1000);
}
```

Interval को production code में `ngOnDestroy` पर साफ करना चाहिए।

#### B. detectChanges()

इसका मतलब है: अभी इसी समय इस component और उसके descendants की change
detection चलाओ।

``` typescript
@Component({
  selector: 'app-counter',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <h2>Count: {{ count }}</h2>
  `
})
export class CounterComponent {
  count = 0;

  constructor(private cdr: ChangeDetectorRef) {}

  updateCount() {
    this.count++;
    this.cdr.detectChanges();
  }
}
```

Execution flow:

1.  Count = 0।
2.  `updateCount()` execute हुआ।
3.  Count = 1।
4.  `detectChanges()` call हुआ।
5.  Component की local change detection तुरंत execute हुई।
6.  UI update हुआ।

#### दोनों में अंतर

  -----------------------------------------------------------------------
  Feature                 markForCheck()          detectChanges()
  ----------------------- ----------------------- -----------------------
  Purpose                 Check के लिए mark करना   तुरंत check करना

  Execution               Next CD cycle           Immediately

  Scope                   Component और relevant   Component और
                          ancestors को dirty mark descendants
                          करना                    

  Performance             Generally preferred     जरूरत के अनुसार

  Use case                External data update    Manual local refresh
  -----------------------------------------------------------------------

याद रखें:

-   `markForCheck()` = Please check me in the next CD cycle.
-   `detectChanges()` = Check me right now.

#### C. detach() और reattach()

`detach()` component को normal change detection tree से अलग कर देता है।

``` typescript
constructor(private cdr: ChangeDetectorRef) {}

ngOnInit() {
  this.cdr.detach();
}

refresh() {
  this.cdr.detectChanges();
}
```

Use case: 10,000 rows के live dashboard को हर update पर check करने के बजाय
निर्धारित refresh points पर manually refresh करना।

दोबारा normal change detection में शामिल करने के लिए:

``` typescript
this.cdr.reattach();
```

### 5. Angular Signals -- Modern Change Detection

Signals Angular में reactive state management का तरीका हैं।

पहले:

``` typescript
count = 0;
```

अब:

``` typescript
count = signal(0);
```

सबसे बड़ा अंतर:

-   Normal variable में Angular को value change होने की जानकारी अपने आप नहीं
    मिलती।
-   Signal में Angular को पता होता है कि कौन-सा component उस Signal पर
    depend करता है।

#### Basic Signal example

``` typescript
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-counter',
  template: `
    <h2>Count: {{ count() }}</h2>

    <button (click)="increment()">
      Increment
    </button>
  `
})
export class CounterComponent {
  count = signal(0);

  increment() {
    this.count.update(value => value + 1);
  }
}
```

Step-by-step:

1.  `signal(0)` से Signal create हुआ।
2.  Template में `count()` read किया।
3.  Angular ने component की dependency track कर ली।
4.  Button click हुआ।
5.  `count.update()` से value 1 हुई।
6.  Angular ने dependent component को dirty mark किया।
7.  Angular change detection में component check हुआ।
8.  UI update हो गया।

**Important:** Signal बदलने का मतलब हर बार उसी क्षण DOM update होना नहीं है।
Angular dependent view को mark करता है और scheduled change detection में
update करता है।

Signals का एक बड़ा फायदा है कि आपको manually `markForCheck()` call करने की
जरूरत सामान्यतः नहीं पड़ती, जब template में Signal read किया गया हो।

#### Signal के मुख्य types और APIs

1.  `signal()` -- Writable reactive state.
2.  `computed()` -- Derived/calculated state.
3.  `effect()` -- Side effects on reactive dependencies.
4.  `input()` -- Signal-based component inputs.
5.  `output()` -- Component event outputs.
6.  `linkedSignal()` -- Writable state linked to another reactive
    source.
7.  `toSignal()` / `toObservable()` -- RxJS और Signals के बीच conversion.

#### 5.1 signal() -- Writable Signal

``` typescript
import { signal } from '@angular/core';

count = signal(0);

// Read
console.log(this.count());

// Set
this.count.set(10);

// Update
this.count.update(value => value + 1);
```

Real-world use cases:

-   Counter
-   Loading state
-   Selected tab
-   Login status
-   Shopping cart item count

#### 5.2 computed() -- Derived State

``` typescript
import { signal, computed } from '@angular/core';

@Component({
  selector: 'app-cart',
  template: `
    <p>Price: {{ price() }}</p>
    <p>Quantity: {{ quantity() }}</p>
    <h2>Total: {{ total() }}</h2>

    <button (click)="quantity.update(q => q + 1)">
      Add Item
    </button>
  `
})
export class CartComponent {
  price = signal(100);
  quantity = signal(2);

  total = computed(() => {
    return this.price() * this.quantity();
  });
}
```

Price ₹100 और Quantity 2 होने पर Total ₹200 होगा। Quantity 3 होने पर Total
₹300 हो जाएगा।

`computed()` lazy और memoized होता है। Dependency बदलने पर इसकी value
invalidate होती है और अगली बार read करने पर recompute होती है।

Use cases:

-   Total price
-   Filtered products
-   Full name from first and last name
-   Dashboard statistics

#### 5.3 effect() -- Side Effects

``` typescript
import { signal, effect } from '@angular/core';

@Component({
  selector: 'app-user',
  template: `
    <button (click)="changeUser()">
      Change User
    </button>
  `
})
export class UserComponent {
  username = signal('Rahul');

  constructor() {
    effect(() => {
      console.log('Username:', this.username());
    });
  }

  changeUser() {
    this.username.set('Amit');
  }
}
```

जब username change होगा तो effect फिर से execute होगा।

Real-world use cases:

-   Logging
-   Analytics events
-   Synchronizing data with browser APIs
-   Local storage synchronization
-   Third-party library integration

दूसरे Signal की value derive करने के लिए `effect()` की जगह `computed()`
इस्तेमाल करना बेहतर है। Effect के अंदर सामान्यतः Signal state को बदलने से बचना
चाहिए।

#### 5.4 input() -- Signal-based Input

पुराना तरीका:

``` typescript
@Input() username!: string;
```

नया तरीका:

``` typescript
import { input, Component } from '@angular/core';

@Component({
  selector: 'app-user',
  template: `
    <h2>{{ username() }}</h2>
  `
})
export class UserComponent {
  username = input<string>('Guest');
}
```

Parent:

``` html
<app-user [username]="userName" />
```

Required input:

``` typescript
username = input.required<string>();
```

Use cases: Reusable UI components, user cards, product cards, dashboard
widgets.

#### 5.5 output() -- Component Events

पुराना तरीका:

``` typescript
@Output() userSelected = new EventEmitter<number>();
```

नया तरीका:

``` typescript
import { output } from '@angular/core';

userSelected = output<number>();

selectUser() {
  this.userSelected.emit(101);
}
```

Parent:

``` html
<app-user
  (userSelected)="handleUser($event)"
/>
```

यह event communication है, Signal state नहीं।

#### 5.6 linkedSignal() -- Advanced Signal

Country और selected city का example:

``` typescript
import { signal, linkedSignal } from '@angular/core';

@Component({
  selector: 'app-location',
  template: `
    <p>Country: {{ country() }}</p>
    <p>City: {{ selectedCity() }}</p>

    <button (click)="country.set('India')">
      India
    </button>

    <button (click)="country.set('USA')">
      USA
    </button>

    <button (click)="selectedCity.set('Custom City')">
      Select Custom City
    </button>
  `
})
export class LocationComponent {
  country = signal('India');

  selectedCity = linkedSignal(() => {
    return this.country() === 'India'
      ? 'Delhi'
      : 'New York';
  });
}
```

Country बदलने पर selectedCity का default linked value update होगा। लेकिन
selectedCity खुद writable भी है।

Use cases:

-   Country → State → City dropdown
-   Product → Default selected variant
-   Category → Default selected filter

#### 5.7 toSignal() और toObservable()

Observable को Signal में convert करना:

``` typescript
users$ = this.http.get<User[]>('/api/users');

users = toSignal(
  this.users$,
  { initialValue: [] as User[] }
);
```

Template:

``` html
<div *ngFor="let user of users()">
  {{ user.name }}
</div>
```

Signal को Observable में convert करना:

``` typescript
users$ = toObservable(this.users);
```

Use case: Existing enterprise application में RxJS APIs, HTTP streams,
WebSocket streams और modern Signal-based UI को साथ में इस्तेमाल करना।

### 6. Default vs OnPush vs Signals -- एक ही example से समझिए

मान लीजिए आपके पास Employee Dashboard है:

-   AppComponent
-   EmployeeListComponent
-   EmployeeCardComponent
-   EmployeeStatsComponent

जब Employee का salary update होता है:

  -----------------------------------------------------------------------
  Strategy                            Angular का behaviour
  ----------------------------------- -----------------------------------
  Default / Eager                     Traversal में eligible components की
                                      bindings check होंगी

  OnPush                              केवल triggered/dirty subtrees check
                                      होंगे

  markForCheck                        Component को अगली CD के लिए dirty
                                      mark करेगा

  detectChanges                       Component और उसके children की local
                                      CD तुरंत चलाएगा

  Signals                             जिन components के templates Signal
                                      read करते हैं, वे dirty mark होंगे
  -----------------------------------------------------------------------

Signals और OnPush को एक साथ इस्तेमाल कर सकते हैं:

``` typescript
@Component({
  selector: 'app-employee',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <h2>{{ employeeName() }}</h2>
    <button (click)="updateName()">
      Update Employee
    </button>
  `
})
export class EmployeeComponent {
  employeeName = signal('Rahul');

  updateName() {
    this.employeeName.set('Amit');
  }
}
```

यहाँ:

1.  Template `employeeName()` read करता है।
2.  Angular dependency track करता है।
3.  Signal update होता है।
4.  Angular इस component को dirty mark करता है।
5.  Scheduled change detection में component check होता है।
6.  DOM update होता है।

आपको `markForCheck()` की आवश्यकता नहीं है।

### 7. Angular में Zone.js और Zoneless क्या है?

Traditional Angular applications में Zone.js asynchronous operations को
track करने में मदद करता है:

-   setTimeout()
-   setInterval()
-   Promise
-   DOM events
-   HTTP-related asynchronous operations

जब asynchronous operation complete होता है, Zone.js Angular को change
detection trigger करने का संकेत देता है।

Zoneless में Angular को change detection के लिए Zone.js पर निर्भर रहने की
जरूरत नहीं होती। Angular explicit notifications के आधार पर जानता है कि कब
update करना है।

उदाहरण:

-   Signal template में update हुआ।
-   `markForCheck()` call हुआ।
-   `AsyncPipe` ने नया value प्राप्त किया।
-   Angular template event execute हुआ।
-   Component input update हुआ।

नोट: Angular v22 से OnPush default strategy है। पुराने Angular versions में
Default/Eager strategy default थी। Project के Angular version के अनुसार
behaviour समझें।

### 8. Real-world project में कौन-सा approach इस्तेमाल करना चाहिए?

मान लीजिए आप एक Enterprise Healthcare Application बना रहे हैं।

  Requirement                                 Recommended approach
  ------------------------------------------- ----------------------------
  Static dashboard component                  OnPush
  User profile state                          signal
  Total appointments                          computed
  API response                                RxJS + toSignal
  API loading state                           signal
  Logging / analytics                         effect
  Parent to child data                        input()
  Child to parent event                       output()
  Dependent dropdown                          linkedSignal
  Third-party library integration             effect / afterRenderEffect
  Manually refresh detached view              detectChanges
  External callback with non-reactive state   markForCheck

Recommendation: नए Angular projects में OnPush + Signals + RxJS का
combination सीखें। हर जगह `detectChanges()` लगाने की आदत न बनाएं।

### 9. Knowledge Test

पहले उत्तर में पाँच प्रश्नों का quiz था:

1.  OnPush component में parent object की property mutate कर दी, लेकिन
    reference नहीं बदला। क्या होगा?
    -   Child हमेशा check होगा
    -   सिर्फ mutation से child check नहीं होगा
    -   पूरा application destroy होगा
2.  `markForCheck()` क्या करता है?
    -   तुरंत local change detection चलाता है
    -   Component को अगली CD के लिए dirty mark करता है
    -   Component को destroy करता है
3.  `detectChanges()` क्या करता है?
    -   Component और उसके descendants को तुरंत check करता है
    -   केवल parent को check करता है
    -   केवल Signal update करता है
4.  `computed()` का सबसे सही use case क्या है?
    -   API request करना
    -   दूसरे Signals से derived value बनाना
    -   DOM element create करना
5.  OnPush component के template में पढ़ा गया Signal बदलता है, तो क्या होगा?
    -   Angular component को dirty mark करेगा
    -   Angular को कुछ पता नहीं चलेगा
    -   Component हमेशा के लिए detach होगा

Official documentation:

-   Skipping component subtrees -- OnPush
-   ChangeDetectorRef -- markForCheck and detectChanges
-   Angular Signals
-   Angular effect()
-   Zoneless Angular

------------------------------------------------------------------------

## User -- Question 2

Signal ke case me bhi aapne bataya ki angular dirty mark karta he next
cd cycle me update hota hai but wo next cd hota kab hai kis basis par
hota wo senerio batao

------------------------------------------------------------------------

## Assistant -- Answer 2

बहुत अच्छा सवाल। Angular Signals को सही तरीके से समझने के लिए यह जानना जरूरी है
कि Signal change होने के बाद Angular को कैसे पता चलता है कि अब Change
Detection चलानी है और वह कब चलती है?

सबसे पहले एक बात समझिए:

**Signal update और Change Detection दो अलग-अलग operations हैं।**

``` typescript
count.set(10);
```

इस statement के execute होते ही:

1.  Signal की value update होती है।
2.  Angular dependent template/view को dirty mark करता है।
3.  Angular change detection के लिए notification देता है।
4.  Angular scheduler CD cycle schedule करता है।
5.  Scheduled cycle में view check होता है।
6.  DOM update होता है।

लेकिन यह जरूरी नहीं कि हर Signal update पर तुरंत अलग CD cycle चले। Angular कई
notifications को एक scheduled cycle में combine कर सकता है।

### 1. Scenario: Button click से Signal update

``` typescript
@Component({
  selector: 'app-counter',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <h2>{{ count() }}</h2>

    <button (click)="increment()">
      Increment
    </button>
  `
})
export class CounterComponent {
  count = signal(0);

  increment() {
    this.count.update(v => v + 1);
  }
}
```

Execution:

1.  User clicks button.
2.  Angular का click event handler execute होता है।
3.  Signal update होता है।
4.  View dirty mark होता है।
5.  CD notification/scheduling होती है।
6.  Scheduled CD execution में Angular relevant view check करता है।
7.  DOM update होता है।

Button click खुद भी Angular का template event है और change detection
notification का source है। इसलिए इस scenario में Signal notification और
event notification दोनों हो सकते हैं।

### 2. Scenario: setTimeout() से Signal update

``` typescript
@Component({
  selector: 'app-counter',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <h2>{{ count() }}</h2>
  `
})
export class CounterComponent {
  count = signal(0);

  ngOnInit() {
    setTimeout(() => {
      this.count.set(10);
    }, 2000);
  }
}
```

#### Situation A: Zone.js enabled application

1.  Angular component initialize हुआ।
2.  `setTimeout()` register हुआ। Zone.js इसे track करता है।
3.  2 seconds बाद callback execute हुआ।
4.  `count.set(10)` हुआ और dependent view dirty mark हुआ।
5.  Timer callback और उससे संबंधित microtasks complete हुए। Angular Zone के
    stable होने पर CD चलाता है।
6.  Angular component check करता है और UI में 10 दिखता है।

#### Situation B: Zoneless application

यहाँ Zone.js CD trigger करने के लिए इस्तेमाल नहीं होता।

लेकिन `count.set(10)` खुद Angular को notification देता है।

``` text
setTimeout callback
       |
       v
count.set(10)
       |
       v
Signal dependency notified
       |
       v
Component marked dirty
       |
       v
Angular scheduler notified
       |
       v
CD scheduled (microtask / scheduler)
       |
       v
Angular checks view
       |
       v
DOM updated
```

Zoneless में भी Signal update होने पर Angular को पता चल जाता है कि CD चलानी
है।

### 3. Scenario: API response से Signal update

``` typescript
@Component({
  selector: 'app-employees',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @if (loading()) {
      <p>Loading...</p>
    }

    @for (employee of employees(); track employee.id) {
      <p>{{ employee.name }}</p>
    }
  `
})
export class EmployeeComponent {
  employees = signal<Employee[]>([]);
  loading = signal(true);

  constructor(private http: HttpClient) {}

  ngOnInit() {
    this.http.get<Employee[]>('/api/employees')
      .subscribe(data => {
        this.employees.set(data);
        this.loading.set(false);
      });
  }
}
```

Execution timeline:

-   T0 -- Component initialize: `loading = true`.
-   T1 -- API request: Server response का इंतजार।
-   T2 -- API response received: `employees.set(data)` और
    `loading.set(false)`.
-   T3 -- Angular notified: Relevant component dirty mark और CD
    schedule।
-   T4 -- UI refreshed: Employee list visible।

दो Signal updates हुए, लेकिन Angular जरूरी नहीं कि दो अलग rendering cycles
चलाए। Scheduler उन्हें एक cycle में process कर सकता है।

### 4. Scenario: setTimeout में Normal variable vs Signal

Normal variable:

``` typescript
@Component({
  selector: 'app-normal',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <h2>{{ count }}</h2>
  `
})
export class NormalComponent {
  count = 0;

  ngOnInit() {
    setTimeout(() => {
      this.count = 10;
    }, 2000);
  }
}
```

Signal:

``` typescript
@Component({
  selector: 'app-signal',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <h2>{{ count() }}</h2>
  `
})
export class SignalComponent {
  count = signal(0);

  ngOnInit() {
    setTimeout(() => {
      this.count.set(10);
    }, 2000);
  }
}
```

Normal variable बदलने से OnPush component अपने आप dirty नहीं होता। Zone.js
enabled होने पर Timer callback के बाद application-level CD चल सकती है, लेकिन
इसका मतलब यह नहीं कि OnPush component हमेशा check होगा।

Signal update dependent view को notify करता है।

### 5. Scenario: एक ही समय में 3 Signal updates

``` typescript
updateData() {
  this.name.set('Amit');
  this.age.set(30);
  this.salary.set(50000);
}
```

क्या Angular तीन बार CD चलाएगा? जरूरी नहीं।

ये तीनों synchronous updates एक ही JavaScript call stack में execute होते हैं।
Angular dependent views को notify करता है और scheduled CD cycle में सभी
latest values पढ़ सकता है।

``` text
name.set()
     |
age.set()
     |
salary.set()
     |
     v
Angular scheduler
     |
     v
One scheduled CD cycle
     |
     v
All latest values reflected in UI
```

### 6. कब Signal update होगा लेकिन UI update नहीं होगा?

  -----------------------------------------------------------------------
  Situation                           Expected behaviour
  ----------------------------------- -----------------------------------
  Signal template में read है और value   Dependent view notified
  बदलती है                             

  Signal component में है लेकिन template  उस component का template dependency
  में read नहीं है                        नहीं बनता

  Signal को same value से set किया     सामान्य equality check के कारण
                                      notification नहीं

  Normal variable update in Zoneless  अपने आप CD notification नहीं

  Detached component का Signal update Detached view सामान्य traversal में
                                      refresh नहीं होगा

  Signal update inside OnPush         Relevant view dirty mark होगा
  component                           
  -----------------------------------------------------------------------

एक और subtle point: अगर आपने Signal को `computed()` में use किया है, तो
computed dependency के invalidation और actual recomputation में भी अंतर है।
Computed value अगली बार read होने पर recompute हो सकती है।

### 7. आखिर Angular CD चलाने का decision किस basis पर लेता है?

Angular को CD schedule करने के लिए notification चाहिए।

  Notification source                  Angular क्या करता है?
  ------------------------------------ ----------------------------------
  Signal read in template updates      Dependent view dirty
  Button / template event              Relevant view dirty
  `markForCheck()`                     View और relevant ancestors dirty
  `ComponentRef.setInput()`            Input change notification
  `AsyncPipe` receives value           Component mark for check
  Zone.js application becomes stable   Zone-based CD cycle

#### Zone.js vs Zoneless

  -----------------------------------------------------------------------
  Feature                 Zone.js                 Zoneless
  ----------------------- ----------------------- -----------------------
  Button click            Zone + Angular event    Angular event
                          handling                notification

  setTimeout              Zone tracks async task  Only explicit Angular
                                                  notification

  Promise                 Zone tracks async task  Only explicit Angular
                                                  notification

  Signal update           Angular notification +  Angular notification
                          scheduled CD            schedules CD
                          coordination            

  Normal variable update  Zone may trigger global No automatic
                          CD                      notification

  markForCheck            Works                   Works
  -----------------------------------------------------------------------

### 8. Interview में इस सवाल का best answer

"When a signal that is consumed by a component template changes, Angular
notifies the framework's change detection scheduler and marks the
dependent view dirty. The scheduler schedules a change detection cycle.
In a zoneless application, Angular uses its own scheduling mechanism,
whereas in a Zone.js-based application, change detection scheduling also
coordinates with NgZone. During the scheduled cycle, Angular refreshes
the relevant views and updates the DOM. Multiple synchronous updates can
be handled in a single cycle."

**सबसे जरूरी बात:** Next CD का मतलब कोई fixed 1 second या 100 milliseconds
नहीं है। इसका मतलब है Angular को notification मिलने पर उसका scheduler अगला
उपयुक्त rendering/change-detection cycle schedule करता है। Browser event
loop और Angular की scheduling के अनुसार यह execute होता है।

------------------------------------------------------------------------

## User -- Question 3

Onpush components tree checking kese hoti he wo bhi samjhao

------------------------------------------------------------------------

## Assistant -- Answer 3

OnPush में सबसे महत्वपूर्ण concept है **Angular पूरे component tree को traverse
तो करता है, लेकिन हर component को check नहीं करता।** जहाँ OnPush subtree
check करने की condition पूरी नहीं होती, वहाँ Angular उस subtree को skip कर
सकता है।

इसे एक real component tree और 5 अलग-अलग scenarios से समझते हैं।

### 1. पहले component tree समझिए

मान लीजिए आपकी application में यह structure है:

``` text
AppComponent (Default)
├── HeaderComponent (Default)
│   └── MenuComponent (Default)
└── DashboardComponent (OnPush)
    ├── EmployeeListComponent (OnPush)
    └── EmployeeDetailComponent (OnPush)
```

इस tree में:

-   AppComponent -- Default
-   HeaderComponent -- Default
-   MenuComponent -- Default
-   DashboardComponent -- OnPush
-   EmployeeListComponent -- OnPush
-   EmployeeDetailComponent -- OnPush

अगर Header में button click हुआ, तो Dashboard भी check होगा?

**नहीं, अगर Dashboard को नया input नहीं मिला और वह independently dirty नहीं
हुआ है, तो Angular उसका OnPush subtree skip करेगा।**

### 2. Scenario 1: Default component में event हुआ

मान लीजिए Header में button click हुआ:

``` html
<!-- header.component.html -->
<button (click)="changeTheme()">
  Change Theme
</button>
```

Expected checking result:

``` text
AppComponent             CHECKED
├── HeaderComponent      CHECKED
│   └── MenuComponent   CHECKED
└── DashboardComponent  SKIPPED
    ├── EmployeeList    SKIPPED
    └── EmployeeDetail  SKIPPED
```

Step-by-step:

1.  Header में event हुआ।
2.  Angular change detection schedule हुई।
3.  Root से traversal शुरू हुआ।
4.  AppComponent check हुआ।
5.  Header और उसके Default descendants check हुए।
6.  Dashboard OnPush है और उसे कोई नया input या अन्य trigger नहीं मिला।
7.  Dashboard और उसके descendants skip हो गए।

### 3. Scenario 2: OnPush component के अंदर event हुआ

``` typescript
@Component({
  selector: 'app-dashboard',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <h2>Dashboard</h2>

    <button (click)="increment()">
      Increment
    </button>

    <app-employee-list />
  `
})
export class DashboardComponent {
  count = 0;

  increment() {
    this.count++;
  }
}
```

Expected checking result:

``` text
AppComponent             CHECKED
├── HeaderComponent      CHECKED
└── DashboardComponent  CHECKED
    ├── EmployeeList    CHECKED
    └── EmployeeDetail  SKIPPED
```

यहाँ एक महत्वपूर्ण बात:

**OnPush component में event होने पर उसके ancestors भी check हो सकते हैं।**

इसलिए Dashboard के ऊपर AppComponent भी check होगा।

Dashboard के अंदर EmployeeList का कोई अलग OnPush boundary नहीं है जो उसे skip
करवाए, इसलिए उसका subtree traverse होगा। लेकिन EmployeeList के नीचे
EmployeeDetail अलग OnPush boundary है, उसे बिना trigger के skip किया जा
सकता है।

### 4. Scenario 3: OnPush Child को नया Input मिला

Parent:

``` typescript
@Component({
  selector: 'app-parent',
  template: `
    <button (click)="changeUser()">
      Change User
    </button>

    <app-child [user]="user" />
  `
})
export class ParentComponent {
  user = { name: 'Rahul' };

  changeUser() {
    this.user = { name: 'Amit' };
  }
}
```

Child:

``` typescript
@Component({
  selector: 'app-child',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <h2>{{ user.name }}</h2>
  `
})
export class ChildComponent {
  @Input() user!: { name: string };
}
```

Flow:

1.  Parent में click event हुआ।
2.  Parent check हुआ।
3.  Angular ने `[user]="user"` binding evaluate की।
4.  पुराना और नया object reference compare किया।
5.  Reference change हुआ।
6.  Child dirty mark हुआ।
7.  Child check हुआ।

अगर Child के अंदर कोई और OnPush grandchild है और उसे नया input नहीं मिला, तो
उसका subtree skip हो सकता है।

### 5. Scenario 4: Parent check हुआ लेकिन Child का Input नहीं बदला

यह OnPush का सबसे important interview scenario है।

Parent Default है और Child OnPush है।

``` typescript
@Component({
  selector: 'app-parent',
  template: `
    <button (click)="increment()">
      Parent Count
    </button>

    <app-child [user]="user" />
  `
})
export class ParentComponent {
  count = 0;
  user = { name: 'Rahul' };

  increment() {
    this.count++;
  }
}
```

Child:

``` typescript
@Component({
  selector: 'app-child',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <h2>{{ user.name }}</h2>
  `
})
export class ChildComponent {
  @Input() user!: { name: string };

  ngDoCheck() {
    console.log('Child checked');
  }
}
```

Parent का button click:

-   Parent check होगा।
-   Child का input binding evaluate होगा।
-   `user` का reference पहले जैसा है।
-   Child को नया input नहीं मिला।
-   Child OnPush है।
-   Child का पूरा subtree skip होगा।

  Component                Result
  ------------------------ ---------
  ParentComponent          Checked
  ChildComponent           Skipped
  Child के अंदर Grandchild   Skipped

यहाँ Parent में हर बार change होने का मतलब Child में change होना नहीं है।

### 6. Scenario 5: OnPush Child के अंदर event हुआ और उसके siblings भी हैं

Tree:

``` text
AppComponent (Default)
├── ProfileComponent (OnPush)
│   └── ProfileButton
└── SettingsComponent (OnPush)
    └── SettingsDetail (OnPush)
```

ProfileButton पर click हुआ।

  Component           Status   Reason
  ------------------- -------- --------------------------
  AppComponent        Check    Ancestor
  ProfileComponent    Check    Event इसके subtree में
  ProfileButton       Check    Event source
  SettingsComponent   Skip     Unrelated OnPush subtree
  SettingsDetail      Skip     Parent subtree skipped

**OnPush event जिस subtree में हुआ है, उस subtree के ancestors check होते हैं;
unrelated clean OnPush sibling subtrees skip होते हैं।**

### 7. Scenario 6: OnPush tree में Signal update

ProfileComponent के अंदर Signal:

``` typescript
@Component({
  selector: 'app-profile',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <h2>{{ username() }}</h2>
    <button (click)="updateName()">
      Update
    </button>
  `
})
export class ProfileComponent {
  username = signal('Rahul');

  updateName() {
    this.username.set('Amit');
  }
}
```

यहाँ Signal केवल ProfileComponent के template में read हुआ है।

जब Signal update होगा:

-   ProfileComponent dirty होगा।
-   Angular के ancestors को traversal के लिए relevant path में शामिल किया
    जाएगा।
-   ProfileComponent check होगा।
-   उसके clean OnPush descendants, जिनके अपने triggers नहीं हैं, skip हो सकते
    हैं।
-   SettingsComponent का unrelated subtree skip होगा।

Signal dependency tracking उस component/view को identify करती है जिसने
Signal read किया है। यह अपने आप उसके सभी descendants को dirty नहीं बनाती।

### 8. पूरा OnPush checking rule एक जगह

  -----------------------------------------------------------------------
  Event / Change                      क्या check होगा?
  ----------------------------------- -----------------------------------
  Default component में event           Default tree check; clean OnPush
                                      subtrees skip

  OnPush component में event            Event वाला subtree और ancestors
                                      check; unrelated OnPush subtrees
                                      skip

  OnPush child को नया input           Child subtree eligible for checking

  Parent check हुआ, Child input same   Clean OnPush Child subtree skip

  OnPush component में Signal update    Signal पढ़ने वाला view dirty;
                                      relevant path traverse

  `markForCheck()`                    View और ancestors dirty mark

  `detectChanges()`                   Current view और उसके descendants की
                                      immediate local checking

  Detached component                  Normal tree traversal में skip
  -----------------------------------------------------------------------

### 9. Practically verify कैसे करें?

हर component में यह lifecycle hook लगाइए:

``` typescript
ngDoCheck() {
  console.log('Checking:', 'ProfileComponent');
}
```

उदाहरण:

``` typescript
export class AppComponent {
  ngDoCheck() {
    console.log('App checked');
  }
}
```

``` typescript
export class HeaderComponent {
  ngDoCheck() {
    console.log('Header checked');
  }
}
```

``` typescript
export class DashboardComponent {
  ngDoCheck() {
    console.log('Dashboard checked');
  }
}
```

अलग-अलग components में click करके Console देखिए।

`ngDoCheck()` component view check होने पर चलता है, लेकिन इससे यह जरूरी नहीं
कि DOM में कुछ बदला हो।

### 10. OnPush tree simulator -- Scenarios

पहले उत्तर में एक interactive conceptual simulator था। उसके scenarios:

1.  Header में click:
    -   Checked: App, Header, Menu
    -   Skipped: Dashboard, Employee List, Employee Detail
2.  Dashboard में click:
    -   Checked: App, Dashboard, Employee List
    -   Skipped: Header, Menu, Employee Detail
3.  Parent में click, Child input same:
    -   Checked: App, Parent
    -   Skipped: Child, Grandchild
4.  Parent में click, Child को नया input:
    -   Checked: App, Parent, Child
    -   Skipped: Grandchild
5.  Profile Signal update:
    -   Checked: App, Profile
    -   Skipped: Settings, Settings Detail

**Senior Angular interview के लिए सबसे महत्वपूर्ण सलाह:**

तीन बातें कभी confuse मत कीजिए:

1.  **Traversal:** Angular tree में किस रास्ते से गुजरता है?
2.  **Checking:** किस component की bindings evaluate होती हैं?
3.  **DOM Update:** किस component के HTML में वास्तव में बदलाव होता है?

ये तीनों अलग-अलग बातें हैं। OnPush का मुख्य फायदा unnecessary component checking
को skip करना है, केवल DOM update को कम करना नहीं।

------------------------------------------------------------------------

## End of transcript

*Note: This is a consolidated Markdown transcript of the Angular Change
Detection discussion in this conversation. Code examples are preserved
as Markdown code blocks for readability.*
