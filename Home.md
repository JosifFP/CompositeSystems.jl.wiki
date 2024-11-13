# CompositeSystems.jl

This package provides a multi-threaded implementation of Sequential Monte Carlo simulation for Composite Generation and Bulk Transmission Power Systems (CSR Assessment).

## Quick start

Installation:
* Get a free academic gurobi licence at [https://www.gurobi.com/academia/academic-program-and-licenses/](https://www.gurobi.com/academia/academic-program-and-licenses/)
* Clone the repo
  ```sh
  git clone https://github.com/JosifFP/CompositeSystems.jl.git

* In VS Code, open the package's folder and run julia in the terminal. Then, run the following commands in julia REPL:
```julia
using Pkg
Pkg.activate(".")
Pkg.instantiate(; verbose = false)
  ```

* Install dependent packages and Gurobi license
  1. Install Gurobi license: https://www.gurobi.com/features/academic-named-user-license
  2. Request license https://portal.gurobi.com/iam/licenses/request
  3. Follow instructions here: https://github.com/jump-dev/Gurobi.jl
  4. In Julia (VS Code), set the GUROBI_HOME environment variable to point to your local installation:
```julia
# On Windows, this might be
ENV["GUROBI_HOME"] = "C:\\Program Files\\gurobi1100\\win64"
# ... or perhaps ...
ENV["GUROBI_HOME"] = "C:\\gurobi1100\\win64"
# On Mac, this might be
ENV["GUROBI_HOME"] = "/Library/gurobi1100/macos_universal2"
# Test the license
a = Ref{Ptr{Cvoid}}()
ret = Gurobi.GRBloadenv(a, C_NULL)
Gurobi._check_ret(a[], ret)
```

* In VSCode or a different code editor, load CompositeSystems:
```julia
using CompositeSystems
## Run one of the test systems:
import PowerModels, Ipopt, JuMP, Dates
import JuMP: JuMP, optimizer_with_attributes, termination_status
import Gurobi, Juniper, Ipopt
include("solvers.jl")

resultspecs = (CompositeAdequacy.Shortfall(), CompositeAdequacy.Utilization())

settings = CompositeSystems.Settings(
   optimizer = gurobi_optimizer,
   jump_modelmode = JuMP.AUTOMATIC,
   powermodel_formulation = OPF.DCPPowerModel,
   select_largest_splitnetwork = false,
   deactivate_isolated_bus_gens_stors = true
)

rawfile_rbts = "./test/data/RBTS/Base/RBTS.m"
relfile_rbts = "./test/data/RBTS/Base/R_RBTS.m"
tseriesfile_rbts = "./test/data/RBTS/SYSTEM_LOADS.csv"

sys = BaseModule.SystemModel(rawfile_rbts, relfile_rbts, tseriesfile_rbts)

#If threaded=true, check: nthreads = Threads.nthreads() and change #threads.
method = CompositeAdequacy.SequentialMCS(samples=10, seed=100, threaded=true)

#Run sequential Monte Carlo Sim. with previous specifications and Gurobi Solver
Shortfall, util = CompositeSystems.assess(sys, method, settings, resultspecs...)

#Extracting metrics:
CompositeAdequacy.val.(CompositeSystems.EENS.(Shortfall, sys.buses.keys))
CompositeAdequacy.val.(CompositeSystems.EDLC.(Shortfall, sys.buses.keys))
CompositeAdequacy.val.(CompositeSystems.SI.(Shortfall, sys.buses.keys))

#Or print results in a excel file:
CompositeAdequacy.print_results(sys, Shortfall)