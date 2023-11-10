A qood quality webb app must not only render items differently, but also the styling is different, e.g. buttons are bigger, the header and footer looks different, simply to allow a qood user experience on a smaller device.  

Desktop view:
![](pictures/responsive/desktop.png)

Mobile view on a cellphone:
![](pictures/responsive/phone_800.png)

To be honest, I do not like CSS breakpoints and the whole hassle with the media. Instead, I wanted a solution which is mainly based on typescript, and only the necessary part is written in CSS.

For that, I first have to recognize device type and orientation. The CDK Layout from the Material package is somehow not for me. I wanted something way much easier, which is not overcomplicated, but does the job.

### DeviceTypeService

As device type, we need only to differentiate `Phone`, `Tablet` and `Desktop`, and there are the two orientations `Portrait` and `Landscape`.
```typescript
export enum DeviceTypes
{
    Phone = 'Phone',
    Tablet = 'Tablet',
    Desktop = 'Desktop'
}

export enum Orientation
{
    Portrait = 'Portrait',
    Landscape = 'Landscape'
}

@Injectable({
    providedIn: 'root'
})
export class DeviceTypeService
{
    public deviceTypeSubject: BehaviorSubject<DeviceTypes> = new BehaviorSubject<DeviceTypes>(DeviceTypes.Desktop);
    public orientationSubject: BehaviorSubject<Orientation> = new BehaviorSubject<Orientation>(Orientation.Landscape);
    public width = 0;
    public height = 0;
    get isHeightXSmall(): boolean
    {
        return this.height <= 400;
    }

    get deviceType(): DeviceTypes
    {
        return this.deviceTypeSubject.value;
    }

    get orientation(): Orientation
    {
        return this.orientationSubject.value;
    }


    constructor()
    {
    }

    public calculateDeviceType(): void
    {
        this.width = window.innerWidth;
        this.height = window.innerHeight;

        // Device Type
        let type: DeviceTypes;
        if (this.width <= 700 || this.height <= 700)
        {
            type = DeviceTypes.Phone;
        }
        else if (this.width <= 1024)
        {
            type = DeviceTypes.Tablet;
        }
        else
        {
            type = DeviceTypes.Desktop;
        }

        if (type !== this.deviceType)
        {
            this.deviceTypeSubject.next(type);
            console.log('resolution: ' + this.width + 'x' + this.height + ' device type: ' + this.deviceType.toString());
        }

        // Orientation
        const o = this.width > this.height ? Orientation.Landscape : Orientation.Portrait;
        if (o !== this.orientation)
        {
            this.orientationSubject.next(o);
            console.log('orientation: ' + this.orientation.toString());
        }
    }
}
```

The `calculateDeviceType()` function must be called like this from any component.

```typescript
@HostListener('window:resize', ['$event'])
onWindowResize(): void
{
    this.deviceTypeService.calculateDeviceType();
}
```

Now we want to set classes on html elements which help us to style them according the device type. For that I have created an Angular directive, which can be used as follows:
```html
<button type="button" (click)="onClick()" mat-raised-button [ngClass]="getClass()" responsiveClass="ngface-button"
        [id]="getData().id"
>
    <span (click)="!isEnabled() ? $event.stopPropagation() : undefined">
        {{getData().label}}
    </span>
</button>
```
And the directive looks like this:
```typescript
@Directive({
    selector: '[responsiveClass]',
    standalone: true
})
export class ResponsiveClassDirective
{
    // tslint:disable-next-line:variable-name
    protected _elementClass: string[] = [];

    @Input()
    responsiveClass!: string;

    @HostBinding('class')
    get elementClass(): string
    {
        return this.getDeviceDependentClass(this.responsiveClass);
    }

    set elementClass(val: string)
    {
        this._elementClass = val.split(' ');
    }

    constructor(public deviceTypeService: DeviceTypeService)
    {
    }

    private getDeviceDependentClass(input: string): string
    {
        const prefixes: string[] = input.split(' ');
        const deviceType = this.deviceTypeService.deviceType;
        const classNames: string[] = [];
        // the class itself
        prefixes.forEach(prefix =>
        {
            classNames.push(prefix);
        });
        // device type
        classNames.push(deviceType);
        if (deviceType === 'Phone' || deviceType === 'Tablet')
        {
            classNames.push('mobile');
        }
        // orientation
        classNames.push(this.deviceTypeService.orientation === 'Portrait' ? 'portrait' : 'landscape');
        const s = classNames.join(' ').toLowerCase();
        //console.log(`input: ${input} => ${s}`);
        return s;
    }
}
```

As a result, the `button` element gets the classes `ngface-button`, `desktop` and `portrait`.
![](pictures/responsive/responsive-classes.png)

Now we can define CSS styles as follows:
```css
//----------------------------------------------------------------------------------------------------------------------
// ngface-button
//----------------------------------------------------------------------------------------------------------------------
.ngface-button {
  margin-right: 20px;
  margin-bottom: 15px;
  max-width: 330px;
}

.ngface-button.phone {
  width: 100% !important;
  min-height: 42px;
  border-radius: 21px !important;
  margin-right: 0;
}
```

But it is also possible to say that the `ngface-form` on a phone shall have the max width of 330px, but only if the orientation is portrait. 

```css
.ngface-form.phone.portrait {
  max-width: 330px;
  margin: auto;
}
```

That's pretty much it. Please see a working demo here: [http://ngface.perit.hu](http://ngface.perit.hu). The sources on [github](https://github.com/nagypet/ngface)
