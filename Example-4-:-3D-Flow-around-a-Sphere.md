In this example, a flow is passing around a fixed sphere. The velocity profile is simulated at two Reynolds numbers: Re = 0.1 and Re = 150, using the parameter files 'sphere_0.1.prm' and 'sphere_150.prm' respectively. This example can be solved using the 'gls_navier_stokes_3d' solver.

The following schematic describes the simulation.

IMAGE!!!!

* bc = 0 (No slip boundary condition)
* bc = 1 (u=1; flow in the x direction)
* bc = 2 (Slip boundary condition)

The structured mesh is built using [gmsh](https://gmsh.info/#Download) Geometry parameters can be adapted in the "Variables" section of the '.geo' file, as shown below. 

<pre><code>
// Variables
gr=1; 		// Global refinement
around=30;  	// Refinement around the sphere
trail=75;	// Refinement of trail of sphere
near_sphere=1.10;	// Progression of cell refinement to sphere surface
downstream=26;		// Length of domain downstream of sphere
upstream=-6;		// Length of domain upstream of sphere (must be negative)
cross_section=10;	// Half the cross-sectional width/height
radius=0.5;		// Radius of sphere
</pre></code>


The domain is sized to give 2-3 vortex loops at Re=100 (downstream=16)


The Reynolds number is varied by maintaining a constant inlet velocity of u=1 and varying the kinematic viscosity of the flow.
<pre><code>
#---------------------------------------------------
# Physical Properties
#---------------------------------------------------
subsection physical properties
    set kinematic viscosity            = 0.01
end
</pre></code>

The forces acting on the sphere are also calculated.
<pre><code>
#---------------------------------------------------
# Force
#---------------------------------------------------
subsection forces
    set verbosity             = verbose
    set calculate forces      = true
    set calculate torques     = false
    set force name            = force
    set output precision      = 10
    set calculation frequency = 1
    set output frequency      = 1
end
</pre></code>


## Re = 0.1

At Re=0.1, the flow is attached to the sphere and there is no recirculation behind the sphere. The flow regime is laminar and steady, and the wake is weak, axisymmetrical, and stable. The flow can therefore be easily solved for steady-state.

<pre><code>
# --------------------------------------------------
# Simulation Control
#---------------------------------------------------
subsection simulation control
  set method                  = steady
  set number mesh adapt       = 0
  set output name             = sphere-output
  set output frequency        = 1
  set subdivision             = 1
end
</pre></code>


The results are visualised by taking a z-normal slice through the centre of the mesh.

IMAGE OF RESULTS!!!!

The drag on the sphere is available in the output file 'force.00.dat'. 
<pre><code>
</pre></code>

## Re = 150

At Re=150, the flow has separated, resulting in an unstable wake and recirculation. It is hence more difficult to converge to a steady-state solution. Therefore, two changes are implemented to allow a steady-state solution to be found. Firstly, the time-stepping method is changed from 'steady' to 'steady_bdf'.

<pre><code>
# --------------------------------------------------
# Simulation Control
#---------------------------------------------------
subsection simulation control
  set method                  = steady_bdf
  set time step        	      = 0.1
  set adapt 		      = true
  set max cfl		      = 1000
  set stop tolerance          = 1e-5
  set adaptative time step scaling = 1.2
  set number mesh adapt       = 0
  set output name             = sphere-output
  set output frequency        = 1
  set subdivision             = 1
end
</pre></code>

The 'steady_bdf' method solves for a steady-state simulation using adjoint time stepping with a bdf1 scheme. An initial time step is used to complete a transient iteration, and with each iteration, the time step is increased. The simulation is considered to have reached steady-state when the L2 norm of the initial residual is lower than stop tolerance at the start of a non-linear solution step, i.e. until the time step is large enough that a pseudo-steady-state has been reached.

Secondly, an initial condition is introduced. Since the Reynolds number is varied by varying the kinematic viscosity, a viscous initial condition is set. Since the solution can easily be found at Re=10, this is used as an initial attempt to hence find the solution at Re=150:

<pre><code>
#---------------------------------------------------
# Initial condition
#---------------------------------------------------
subsection initial conditions
    set type = viscous
    set viscosity = 0.1
end
</pre></code>


