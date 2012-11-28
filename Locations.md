Related discussion: https://groups.google.com/forum/#!searchin/rapidsms/locations/rapidsms/oBQiDFNmKAc/bIRl5hPk9dEJ

The locations models reside within rapidsms.contrib.locations (https://github.com/rapidsms/rapidsms/tree/master/lib/rapidsms/contrib/locations). They are designed using the ExtensibleModel class (see [[ExtensibleModels]] for more information), and therefore are necessarily sparse to allow for the variety of uses that projects will require to represent locations. The rapidsms.contrib.locations module makes certain assumptions about these uses, and rapidsms.contrib.locations.nested provides additional features for an alternate set of requirements and assumptions. For more information about which configuration is appropriate, see Choosing Locations below.

## Locations model field reference

The following is a brief summary of the models and fields within the locations module. For further details on the fields and methods of the models, consult the code itself.

### Point

Point is a basic lat-lon coordinate for tying an abstract, conceptual location (such as "Joe's Crab Shack") to a concrete, physical location on a map. Currently, this is the only geospatial information captured within rapidsms models.

```
Point.latitude
Point.longitude
```

### LocationType

This is a basic class for designating different types of Locations.

```
LocationType.slug
LocationType.name
```

### Location

```
Location.point : FK to Point
Location.type : FK to LocationType
Location.parent : along with parent_type and parent_id, defines generic foreign key
```

### rapidsms.contrib.locations.nested

The nested module doesn't define any models, but rather adds functionality to the Location model. In this way, apps that are only concerned with the basic Location functionality can operate alongside apps that require the additional functionality.

* Location.tree_parent : FK to self, this is a concrete foreign key to the Location model)
* Location.name : in locations.nested, the Location model itself is used rather than inherited from, therefore it needs a concrete name
* mptt : locations.nested introduces a dependency to django-mptt, and registers the Location model as a proper tree (using the nested set design pattern).

## ChoosingLocations

A longer discussion of design decisions surrounding Locations can be found here (http://groups.google.com/group/rapidsms/t/a014220c53662807). However, the following attempts to summarize the different configurations and uses of the two locations modules.

### Just rapidsms.contrib.locations

For a project with the following requirements or assumptions, rapidsms.contrib.locations alone will be sufficient.

Locations are things that carry a lot of information, and particular entities within the project domain can be themselves treated as Locations in a meaningful way (in other words, a water point IS-A location).

Administrative boundaries are used for navigation (for instance, each Location may have a dashboard specifically for that location, to which a user can navigate to the direct children of the Location) and for mapping only.

The administrative boundary heirarchy is well-known and fixed, and each type of administrative boundary has very different behavior (i.e., always 3 levels, Country, Province/State, City/Village).

If these requirements sound similar to your project's needs, the best way to implement is to extend Location and provide a concrete model for each class. The following is an example from the source:

```python
class Country(Location):
    name = models.CharField(max_length=100)
    iso_code = models.CharField("ISO Code", max_length=2)

    class Meta:
        verbose_name_plural = "countries"

    @property
    def label(self):
        return self.iso_code.upper()

class State(Location):
    name = models.CharField(max_length=100)
    usps_code = models.CharField("USPS Code", max_length=2,
        help_text="The two-letter state abbreviation")

    @property
    def label(self):
        return self.usps_code.upper()

class City(Location):
    name = models.CharField(max_length=100)

    class Meta:
        verbose_name_plural = "cities"
```

### rapidsms.contrib.locations.nested

If your project has needs similar to the following:

Locations are merely administrative boundaries; particular entities within the project domain can't be treated as Locations in a meaningful way, as they differ so greatly in behavior that it'd be comparing apples to oranges (in other words, a water point HAS-A location, and is too different from a HealthFacility to do much cross-comparison).
Administrative boundaries are used for reporting and aggregation of gathered data.

The administrative boundary heirarchy occasionally changes, and is largely arbitrary across different subtrees, however all administrative boundaries serve the same basic purpose of aggregating data (i.e., Uganda has 5 administrative boundary levels, whereas Rwanda has 3).

In this case, the nested module may be a good thing to add. To configure, you must first install django-mptt. From your project folder (and within your virtualenv if using one):

```
pip install django-mptt
```

and add rapidsms.contrib.locations.nested to your INSTALLED_APPS in settings.py. This adds many fields to the existing Locations model, and additional methods and managers to allow you to efficiently walk a large tree structure. In this case you'll want to create different LocationTypes for each type of administrative boundary, rather than creating separate classes for each.

```python
LocationType.objects.create(name='Country',slug='country')
LocationType.objects.create(name='District',slug='district')
u = Location.objects.get(type__name='Country',name='Uganda')
report_locations = u.get_descendants(include_self=True).all() # expand the entire subtree underneath Uganda in one lookup
```