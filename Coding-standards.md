All standards on this page should be followed by all developers!

# String comparison
When doing string comparison, use [string.equals](http://msdn.microsoft.com/en-us/library/c64xh8f9(v=vs.110).aspx) _always_. The _only_ exception is when working with Linq, because Linq doesn't support it. For the StringComparison argument, please use _InvariantCultureIgnoreCase_. This ensures that string comparison will be completely agnostic (case and otherwise), meaning fewer bugs will crop up.

# GUIDs
When creating a new Guid, ALWAYS use Guid.NewGuid()!