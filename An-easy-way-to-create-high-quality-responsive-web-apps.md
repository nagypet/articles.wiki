<!-- TOC -->
    * [DeviceTypeService](#devicetypeservice)
    * [ResponsiveClassDirective](#responsiveclassdirective)
    * [CSS](#css)
<!-- TOC -->

A qood quality webb app must not only render items differently than the desktop version, but also the styling must be different, e.g. buttons are bigger, the header and footer looks different, everything has to be optimized to show the content on a tiny screen.  

Lets see this example. Desktop view:
![](pictures/responsive/desktop.png)

Mobile view on a cellphone:
![](pictures/responsive/phone_800.png)

To be honest, I do not like CSS breakpoints and the whole hassle with the media. Instead, I wanted a solution which is mainly based on typescript, and only the necessary part is written in CSS.

For that, I first made a DeviceTypeService which delivers device type and orientation. The CDK Layout from the Material package is somehow not for me. I wanted something way much easier, which is not overcomplicated, but does the job.

### DeviceTypeService

As device type, we need only to differentiate `Phone`, `Tablet` and `Desktop`, and there are the two orientations `Portrait` and `Landscape`.
```typescript
@Injectable({
    providedIn: 'root'
})
export class DeviceTypeService
{
    // tslint:disable-next-line:variable-name
    private _deviceTypeSubject: BehaviorSubject<DeviceTypes> = new BehaviorSubject<DeviceTypes>(DeviceTypes.Desktop);
    get deviceTypeSubject(): BehaviorSubject<DeviceTypes>
    {
        return this._deviceTypeSubject;
    }

    // tslint:disable-next-line:variable-name
    private _orientationSubject: BehaviorSubject<Orientation> = new BehaviorSubject<Orientation>(Orientation.Landscape);
    get orientationSubject(): BehaviorSubject<Orientation>
    {
        return this._orientationSubject;
    }

    // tslint:disable-next-line:variable-name
    private _width = 0;
    get width(): number
    {
        return this._width;
    }

    // tslint:disable-next-line:variable-name
    private _height = 0;
    get height(): number
    {
        return this._height;
    }

    get isHeightXSmall(): boolean
    {
        return this.height <= 450;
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
        this._width = window.innerWidth;
        this._height = window.innerHeight;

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
        const ori = this.width > this.height ? Orientation.Landscape : Orientation.Portrait;
        if (ori !== this.orientation)
        {
            this.orientationSubject.next(ori);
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

### ResponsiveClassDirective
Now we want to set classes on html elements which help us to style them according the device type. For that I have created an Angular directive, which can be used as follows:
```html
<button type="button" responsiveClass="ngface-button" [id]="getData().id">
  {{getData().label}}
</button>
```
And the directive looks like this:
```typescript
@Directive({
    selector: '[responsiveClass]',
    standalone: true
})
export class ResponsiveClassDirective implements OnChanges
{
    // tslint:disable-next-line:variable-name
    protected _elementClass = '';

    @Input()
    responsiveClass!: string;

    @HostBinding('class')
    get elementClass(): string
    {
        return this.getDeviceDependentClass(this._elementClass);
    }

    set elementClass(val: string)
    {
        this._elementClass = val;
    }

    constructor(public deviceTypeService: DeviceTypeService)
    {
    }

    ngOnChanges(changes: SimpleChanges): void
    {
        this._elementClass = this.responsiveClass;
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

As a result, the `button` element gets the classes `ngface-button`, `mobile`, `phone` and `portrait`.
![](pictures/responsive/responsive-classes.png)

### CSS

Now we can define CSS styles as follows:

```css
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
