<!-- TOC -->
* [Introduction](#introduction)
* [Frontend](#frontend)
  * [widget-demo-form.component.html](#widget-demo-formcomponenthtml)
  * [widget-demo-form.component.ts](#widget-demo-formcomponentts)
  * [ngface-autocomplete.component.html](#ngface-autocompletecomponenthtml)
  * [ngface-autocomplete.component.ts](#ngface-autocompletecomponentts)
  * [autocomplete-value-set-provider.ts](#autocomplete-value-set-providerts)
* [Backend](#backend)
  * [Autocomplete.java](#autocompletejava)
  * [WidgetDemoComponentDTO.java](#widgetdemocomponentdtojava)
  * [WidgetDemoComponentController.java](#widgetdemocomponentcontrollerjava)
  * [WidgetDemoComponentView.java](#widgetdemocomponentviewjava)
<!-- TOC -->

# Introduction
The autocomplete feature is a must-have in any modern web based user interface. Of course Angular Material contains an Autocomplete component, but out-of-the-box it supports only local filtering among the options. This works great if you have only a couple of options, maybe less than 200, but fails as soon you want to have autocomplete with many options, because the loading time of the page will exceed the acceptable limit.

![](pictures/autocomplete/remote.png)

In such cases we must interact with the backend in an appropriate manner. The approach is as follows.

- We select the distinct set of street names in the backend at first without any selection criteria. If the result set contains less than 100 items, we will create an autocomplete widget with 'local' value set. This means, all the options will be transferred to the frontend at once, and filtering the list is done within the frontend as user types in the text box.   

- Otherwise, if the result set contains more than 100 items, we will create a 'remote' autocomplete widget.  
- A flag signals, the list is truncated. That is shown with '...' at the last position of the list.
- If the user starts typing in some text, the frontend will query the backend providing the text as selection criteria. If the result set is smaller than 100 items, the complete result set will be displayed.

![](pictures/autocomplete/filtered.png)

- We have to solve in the frontend, that there is a small delay between the key-down event and calling the backend for a new filtered result set, because otherwise we would overload the backend. This is done in an elegant way with the `debounceInput` directive.

# Frontend

## widget-demo-form.component.html

```html
<div class="row ngface-row">
  <ngface-autocomplete [formdata]="formData" widgetid="autocomplete" class="col-sm"></ngface-autocomplete>
  <ngface-autocomplete [formdata]="formData" widgetid="autocomplete-streets" class="col-sm"
    (onAutocompleteRequest)="onAutocompleteRequest($event)"
    ></ngface-autocomplete>
</div>
```
## widget-demo-form.component.ts

```typescript
onAutocompleteRequest($event: AutocompleteRequest): void
{
  this.demoFormTableService.getColumnFilterer('street', $event.searchText).subscribe(filterer =>
  {
    console.log(filterer);
    $event.valueSetProvider.valueSet = filterer.valueSet;
  });
}
```

## ngface-autocomplete.component.html
```html
<mat-form-field class="ngface-input-field" [floatLabel]="floatLabelControl.value" [subscriptSizing]="'dynamic'">
    <mat-label>{{getData().label}}</mat-label>
    <input type="text" matInput
           [formControl]="formControl"
           [placeholder]="getData().placeholder !== null ? getData().placeholder : ''"
           [required]="isRequired()"
           [matAutocomplete]="auto"
           [errorStateMatcher]="errorStateMatcher"
           (debounceInput)="onSearchTextChange($event)"
           [debounceTime]="500"
    >
    <mat-autocomplete #auto="matAutocomplete">
        <mat-option *ngFor="let option of valueSetProvider.filteredOptions | async" [value]="option">
            {{option}}
        </mat-option>
    </mat-autocomplete>
    <mat-hint>{{getData().hint}}</mat-hint>
    <mat-error *ngIf="formControl.errors">{{getValidationErrors()}}</mat-error>
</mat-form-field>
```

## ngface-autocomplete.component.ts
```typescript
export interface AutocompleteRequest
{
    widgetId: string;
    searchText: string;
    valueSetProvider: AutocompleteValueSetProvider;
}

@Component({
    selector: 'ngface-autocomplete',
    templateUrl: './ngface-autocomplete.component.html',
    styleUrls: ['./ngface-autocomplete.component.css'],
    imports: [
        MatFormFieldModule,
        MatOptionModule,
        MatSelectModule,
        NgForOf,
        NgIf,
        ReactiveFormsModule,
        MatAutocompleteModule,
        MatInputModule,
        AsyncPipe,
        DebounceInputDirective,
        A11yModule,
    ],
    standalone: true
})
export class NgfaceAutocompleteComponent extends InputBaseComponent implements OnChanges
{
    @Output()
    onAutocompleteRequest: EventEmitter<AutocompleteRequest> = new EventEmitter();

    valueSetProvider = new AutocompleteValueSetProvider();

    constructor()
    {
        super();
    }


    ngOnChanges(changes: { [propName: string]: SimpleChange }): void
    {
        super.ngOnChanges(changes);
        this.valueSetProvider.valueSet = this.getData().data.extendedReadOnlyData.valueSet;
    }


    getData(): Ngface.Autocomplete
    {
        const widget = this.formdata?.widgets[this.widgetid];
        if (!widget || widget?.type !== 'Autocomplete')
        {
            return {
                type: 'Autocomplete',
                data: {
                    type: 'Autocomplete.Data',
                    value: '',
                    extendedReadOnlyData: {valueSet: {remote: false, truncated: false, values: []}}},
                placeholder: 'widget id: ' + this.widgetid,
                label: 'undefined label',
                validators: [],
                enabled: false,
                id: '',
                hint: ''
            };
        }
        return this.formdata?.widgets[this.widgetid] as Ngface.Autocomplete;
    }


    onSearchTextChange($event: string): void
    {
        if (this.valueSetProvider.isRemote())
        {
            this.onAutocompleteRequest.emit({widgetId: this.widgetid, searchText: $event, valueSetProvider: this.valueSetProvider});
        }
        else
        {
            this.valueSetProvider.searchText = $event;
        }
    }
}
```

## autocomplete-value-set-provider.ts

```typescript
export class AutocompleteValueSetProvider
{
    // valueSet
    // tslint:disable-next-line:variable-name
    private _valueSet?: Ngface.ValueSet;

    set valueSet(value: Ngface.ValueSet)
    {
        this._valueSet = value;
        if (!value.remote)
        {
            this._filteredOptions = this._searchText.pipe(
                startWith(''),
                map(i => this.filter(i || ''))
            );
        }
        else
        {
            const items = value.values.map(i => i.text);
            if (value.truncated)
            {
                items.push('...');
            }
            this._filteredOptions = new Observable<string[]>(observer =>
            {
                observer.next(items);
                observer.complete();
            });
        }
    }

    // searchText
    // tslint:disable-next-line:variable-name
    private _searchText: Subject<string> = new Subject<string>();

    set searchText(value: string)
    {
        this._searchText.next(value);
    }

    // filteredOptions
    // tslint:disable-next-line:variable-name
    private _filteredOptions: Observable<string[]> = new Observable<string[]>();
    get filteredOptions(): Observable<string[]>
    {
        return this._filteredOptions;
    }

    private filter(value: string): string[]
    {
        const filterValue = value.toLowerCase();

        if (!this._valueSet)
        {
            return [];
        }

        return this._valueSet.values
            .map(i => i.text)
            .filter(item => item.toLowerCase().includes(filterValue));
    }

    public isRemote(): boolean
    {
        return !!this._valueSet?.remote;
    }
}
```

# Backend

## Autocomplete.java

```java
@ToString(callSuper = true)
@EqualsAndHashCode(callSuper = false)
public class Autocomplete extends Input<Autocomplete.Data, String, Autocomplete>
{
    public Autocomplete(String id)
    {
        super(id);
    }


    @Override
    protected Data createDataFromSimpleValue(String value)
    {
        return new Data(value);
    }


    @Override
    protected List<Class<?>> getAllowedValidators()
    {
        return List.of(Required.class, Size.class, Email.class, Pattern.class);
    }


    //-----------------------------------------------------------------------------------------------------------------
    // Data class
    //-----------------------------------------------------------------------------------------------------------------
    @ToString(callSuper = true)
    @Getter
    @EqualsAndHashCode(callSuper = true)
    public static class Data extends Value<String>
    {
        private ExtendedReadOnlyData extendedReadOnlyData = new ExtendedReadOnlyData();

        // Json
        private Data()
        {
            super(null);
        }

        public Data(String value)
        {
            super(value);
        }


        // This part is only needed to render the widget, but will never be submitted back
        @lombok.Data
        public static class ExtendedReadOnlyData
        {
            private final ValueSet valueSet = new ValueSet(false);

            public void options(Collection<String> options)
            {
                List<String> sortedOptions = options.stream().filter(StringUtils::isNotBlank).sorted(Comparator.nullsFirst(Comparator.naturalOrder())).toList();
                this.valueSet.values(sortedOptions);
            }
        }
    }
}
```

## WidgetDemoComponentDTO.java

```java
public class WidgetDemoComponentDTO extends ComponentDTO
{
    ...
    public static final String AUTOCOMPLETE_ID = "autocomplete";
    public static final String AUTOCOMPLETE_STREETS_ID = "autocomplete-streets";

    ...
    @DTOValue(id = AUTOCOMPLETE_ID)
    private Autocomplete.Data autocompleteData;

    @DTOValue(id = AUTOCOMPLETE_STREETS_ID)
    private Autocomplete.Data autocompleteStreetsData;
}
```

## WidgetDemoComponentController.java

```java
@Service
@RequiredArgsConstructor
@Slf4j
public class WidgetDemoComponentController implements ComponentController<DemoComponentDTO, Long>
{
    private final AddressService addressService;


    @Override
    public WidgetDemoComponentDTO getForm(Long id)
    {
        ...
        
        // The data
        data = new WidgetDemoComponentDTO();

        ...
        data.setAutocompleteData(getAutocompleteDistrictsData(null));
        data.setAutocompleteStreetsData(getAutocompleteStreetsData(null));

        return data;
    }


    private Autocomplete.Data getAutocompleteDistrictsData(String value)
    {
        Autocomplete.Data data = new Autocomplete.Data(value);
        List<String> distinctDistricts = this.addressService.getDistinctDistricts(null);
        data.getExtendedReadOnlyData().options(distinctDistricts);
        return data;
    }


    private Autocomplete.Data getAutocompleteStreetsData(String value)
    {
        Autocomplete.Data data = new Autocomplete.Data(value);
        List<String> distinctStreets = this.addressService.getDistinctStreets(null);
        data.getExtendedReadOnlyData().options(distinctStreets);
        return data;
    }
}
```

## WidgetDemoComponentView.java

```java
@RequiredArgsConstructor
public class WidgetDemoComponentView implements ComponentView
{
    private final WidgetDemoComponentDTO data;


    @Override
    public Form getForm()
    {
        return new Form("widget-demo-form")
            ...
            .addWidget(new Autocomplete(WidgetDemoComponentDTO.AUTOCOMPLETE_ID)
                .label("Autocomplete")
                .data(this.data.getAutocompleteData())
                .placeholder("District")
                .hint("Which district?")
                .addValidator(new Required("District is mandatory!"))
            )
            .addWidget(new Autocomplete(WidgetDemoComponentDTO.AUTOCOMPLETE_STREETS_ID)
                .label("Street")
                .data(this.data.getAutocompleteStreetsData())
                .placeholder("Street")
                .hint("Which street?")
            );
    }
}
```

Try this out: [http://ngface.perit.hu](http://ngface.perit.hu)

Sources on [github](https://github.com/nagypet/ngface)