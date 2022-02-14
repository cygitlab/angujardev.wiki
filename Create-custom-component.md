`ng generate component servers`

`ng g c  servers`


***
Inline template or style

`@Component({`
  `selector: 'app-root',`
  `template: ``
    `<h1>Tour of Heroes</h1>`
    `<app-hero-main [hero]="hero"></app-hero-main>`
  ``,`
  `styles: ['h1 { font-weight: normal; }']`
`})`
`export class HeroAppComponent {`
`/* . . . */`
`}`
