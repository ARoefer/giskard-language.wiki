This page describes the concept for controllers and the syntax of the language.

# Concept (ToDo)
The current idea is to define a controller as an expression that returns a *qp* structure. The definition of this structure is not completely clear yet. Essentially it's a dictionary but it's not clear yet whether it should be implemented that way.

# Characters
A list of control characters used in the controllers:
* *;* ends a declaration.
* *{* & *}* begin and end a scope.
* *[* & *]* begin and end lists.
* *"* begins and ends strings.

# Datatypes
A list of datatypes available in the controller language:
* *scalar* a normal scalar value.
* *vec3* a three dimensional vector.
* *rot* a rotation.
* *frame* a frame consisting of orientation and translation.
* *string* a character sequence.
* *softC* a soft constraint.
* *hardC* a hard constraint.
* *contC* a controllable constraint.
* *qp* the result vector of a qp-solver. The definition is not entirely clear yet, but it should contain a mapping of the controllable constraints to the resulting values. Maybe this should be a more general dictionary datatype.
* *list* a list of things. It's not clear yet whether the things should all be of the same type.

# Modules
Modules are small named units that can model constants or functions. Modules are declared using the keyword *def* followed by the module's name:

    def myModule: ...  

The declaration is followed by a definition. This definition can either be a constant expression, or a function:

    def pi: 3.1415;
    
    def square: {
        out = input("a") * input("a");
    };

## Module Inputs
Modules that model functions can declare inputs. These inputs are named and typed. The current proposal is to not expose them on the declaration's level, but in the definition. Inputs are declared using the `input<type>(<name>)` statement. There is an input statement for each datatype. To declare a *vec3* input with the name _foo_, `inputVec3("foo")` is used.

When calling a module, the inputs can be supplied with data in two ways. The first is supplying them implicitly by passing the parameters in the order in which the inputs are declared. The second way is to name the inputs explicitly i.e. `foo(bar=3, lol=5)`. The second method allows to omit data. It is not clear yet whether this is desirable and what to do with unassigned inputs. 

### The *!EXPOSE*-Statement
The *!EXPOSE* statement (not married to that specific keyword) is a shorthand for exposing the inputs of a sub-module without having to manually rebind them:

    def planePointDist: {
        out = (inputVec3("p") - inputVec3("a")) * inputVec3("n");
    };

    def absPlanePointDist: {
        out = abs(planePointDist(!EXPOSE));
    };

    def foo: {
        ...
        bla = absPlanePointDist(point, plane, normal);
        ...
    };

This is mainly intended to expose large inputs like the joint inputs of a robot. In that case it also allows to abstract away from the specific robot, which should make automatic generation a lot easier. So far it is not completely clear, how to limit the amount of inputs that are exposed an whether such a feature is needed. One idea would be to combine *!EXPOSE* with the explicit method of addressing inputs and expose only the inputs, which have not been addressed. Another thing that is unclear yet, is what happens when *!EXPOSE* is used multiple times in the same scope on modules which declare inputs under the same names.

## Module Outputs 
Outputs expose internal expressions of a module to the outside. To make controllers more readable, there are two kinds of outputs. 

*Singular outputs* are used in modules which only expose one expression. They are defined using `out = <expression>`. The modules can then be used like regular functions in other expressions:

    def square: {
        out = input("a") * input("a");
    };

    def foo: {
        ...
        bla = square(6);
        ...
    };

*Multi outputs* are used in cases where the module exposes more than one expression. They are defined using `out.<name> = <expression>` and will be available from the outside under the given name. This can be very useful when modelling a robot as a module:

    def myBot: {
        ...
        out.rightEE = <frame expression>;
        out.hardConstraints = <list of hard constraints>;
        out.controllableConstraints = <list of controllable constraints>;
    };

    def myController: {
        bot = myBot(<inputs>);
        toolFrame = bot.rightEE * <frame>;
        ...
    };

## Lists
Lists are mostly used to accumulate constraints from multiple modules. The *+* operator can be used on two lists or a list and an element to form a new list. Single elements can only be attached at the end lists. A quick example:

    l1 = [a,b];
    l2 = l1 + c;  # l2 = [a,b,c]
    l3 = c + l1;  # Doesn't work
    l4 = l1 + l2; # l4 = [a,b,a,b,c]

## Operators
* _scalar a **+** scalar b = scalar_: Scalar addition
* _scalar a **-** scalar b = scalar_: Scalar subtraction
* _scalar a * scalar b = scalar_: Scalar multiplication
* _scalar a / scalar b = scalar_: Scalar division
* _scalar a * vec3 b = vec3_: Scaling of *b* by factor *a*
* _vec3 a * scalar b = vec3_: Scaling of *a* by factor *b*
* _vec3 a **+** vec3 b = vec3_: Vector addition
* _vec3 a **-** vec3 b = vec3_: Vector subtraction
* _vec3 a * vec3 b = scalar_: Dot product of *a* and *b*
* _frame a * vec3 b = vec3_: Vector *b* transformed by frame *a*
* _rotation a * vec3 b = vec3_: Vector *b* rotated by rotation *a*
* _frame a * frame b = frame_: Frame *b* transformed by frame *a*
* _rotation a * rotation b = rotation_: Rotation *b* rotated by rotation *a*
* _list a *+* list b = list_: List concatenation
* _list a *+* b = list_: Append *b* to list *a*

## Attributes
* _vec3.**x**/ vec3.**y** /vec3.**z** = scalar_: *x,y,z* coordinate of a vector
* _frame.**pos** = vec3_: Translation of a frame
* _frame.**rot** = rotation_: Orientation of a frame

## Native Functions
A list of functions provided by the language.

* *frame **frame**(rotation r, vec3 p)*: Constructs a frame with orientation *r* and translation *p*
* *frame **invert**(frame f)*: Inverse of *f*

* *rotation **rotation**(scalar x, scalar y, scalar z, scalar w)*: Constructs a rotation from Quaternion *(x,y,z,w)*. The values have to be constant.
* *rotation **rotation**(vec3 axis, scalar angle)*: Constructs a rotation from *axis* and *angle*
* *rotation **slerp**(rotation a, rotation b, scalar t)*: Spherically interpolated rotation at point *t* between *a* and *b*
* *rotation **invert**(rotation r)*: Inverse of *r*

* *scalar **abs**(scalar x)*: Absolute value of *x*
* *scalar **sin**(scalar x)*: Sine of angle *x*
* *scalar **cos**(scalar x)*: Cosine of angle *x*
* *scalar **tan**(scalar x)*: Tangent of angle *x*
* *scalar **asin**(scalar x)*: Arcsine of angle *x*
* *scalar **acos**(scalar x)*: Arccosine of angle *x*
* *scalar **atan**(scalar x)*: Arctangent of angle *x*
* *scalar **fmod**(scalar x, scalar m)*: *x* modular *m*
* *scalar **max**(scalar a, scalar b)*: Larger value of *a* and *b*
* *scalar **min**(scalar a, scalar b)*: Smaller value of *a* and *b*
* *scalar **norm**(vec3 a)*: Magnitude of *a*

* *vec3 **cross**(vec3 a, vec3 b)*: Cross product of *a* and *b*
* *vec3 **vec3**(scalar x, scalar y, scalar z)*: Constructs the vector *(x,y,z)*.
* *vec3 **vec3**(rotation r)*: Rotation vector of *r*

* *softC **softConstraint**(scalar min, scalar max, scalar weight, scalar e, string name)*: A soft constraint bounding the alteration of *e* by *min* and *max*.
* *hardC **hardConstraint**(scalar min, scalar max, scalar e)*: A hard constraint bounding the alteration of *e* by *min* and *max*.
* *contC **controllableConstraint**(scalar min, scalar max, scalar weight, scalar e, string name)*: A controllable constraint declaring *e* controllable and bounding the alteration of *e* by *min* and *max*.

* *qp **QP**(contC[] cc, softC[] sc, hardC[] hc)*: A QP-Solver operating with controllable constraints *cc*, soft constraints *sc* and hard constraints *hc* 