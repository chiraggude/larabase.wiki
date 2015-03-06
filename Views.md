#### Paginating an Index view 
* Go to its corresponding Controller and instead of using: `$reports = Report::All();`
* To paginate 5 items: `$reports = Report::paginate(5);`
* And in index.blade.php add the following line:  `{{ $reports->links() }}`
