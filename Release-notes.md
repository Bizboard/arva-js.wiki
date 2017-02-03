## 1.2

### API changes:

* DataBoundScrollView's options.orderBy is now passed to Model instances as parameters, instead of one model and one object containing both a model and the renderable belonging to it.
```orderBy = function(newModel, {model})``` should now become ```orderBy = function(newModel, existingModel)```
