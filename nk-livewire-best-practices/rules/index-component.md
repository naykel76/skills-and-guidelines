# Index Component

## Rules

- Render the configured `index.columns` in order.
- Render the actions in `index.buttons` using the button mappings in the
  [resource config rules](resource-config.md). Omit the actions column when
  there are no row actions.

## Base structure

The optional query override shows where to customize the index query.

```php +code
use App\Models\Model;
use Naykel\Gotime\Livewire\BaseIndex;

new class extends BaseIndex
{
    protected string $modelClass = Model::class;

    protected function configKey(): string
    {
        return 'resource';
    }

    protected function query($query)
    {
        return $query;
    }
};
```

## Sort

Add the `Sortable` trait and call `applySorting()` when a default sort or
clickable sorting is requested.

For a default sort, set `index.sortColumn` in the resource config. Set
`index.sortDirection` if a direction is specified. GoTime defaults to
ascending.

```php +code
use Naykel\Gotime\Traits\Sortable;

new class extends BaseIndex
{
    use Sortable;

    protected function query($query)
    {
        return $this->applySorting($query);
    }
}
```

Add clickable headers only for the columns explicitly selected for sorting.

```html +code-blade
<x-gt-table.th wire:click="sortBy('column')" sortable :direction="$this->getSortDirection('column')"> Column </x-gt-table.th>
```

## Search

Add the `Searchable` trait when searching is required.

```php +code
protected function query($query)
{
    return $this->applySearch($query);
}
```

## Combining methods

Each assignment must do one thing. Eager loading, sorting, and searching each
get their own line — never combine them into a single chained assignment.

```php +code
use Naykel\Gotime\Traits\Searchable;
use Naykel\Gotime\Traits\Sortable;

new class extends BaseIndex
{
    use Searchable, Sortable;

    protected function query($query)
    {
        $query = $query->with('relation');
        $query = $this->applySorting($query);
        $query = $this->applySearch($query);

        return $query;
    }
}
```

## Blade template

```html +code-blade
<div>
    <!-- create button will be placed here. still some refinement needed -->
    <x-gt-table>
        <x-slot:thead>
            <tr>
                <x-gt-table.th wire:click="sortBy('column')" sortable :direction="$this->getSortDirection('column')"> Column </x-gt-table.th>
                <x-gt-table.th> </x-gt-table.th>
            </tr>
        </x-slot:thead>
        <x-slot:tbody>
            @forelse($this->items as $item)
                <tr wire:key="{{ $item->id }}">
                    <td>{{ $item->column }}</td>
                    <td class="whitespace-nowrap tar">
                        <!-- Render buttons in the actions cell exactly as defined in `index.buttons` config. -->
                    </td>
                </tr>
            @empty
                <tr>
                    <td class="tac pxy" colspan="2">No records found...</td>
                </tr>
            @endforelse
        </x-slot:tbody>
    </x-gt-table>
    {{ $this->items->links('gotime::pagination.livewire') }}

    {{-- Include when form-modal is requested --}}
    <livewire:admin::resource.form-modal />
</div>
```
