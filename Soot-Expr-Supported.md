Below is the interface hierarchy of Soot classes that represent expressions. The interfaces that are starred are support by KeyFinderDroid. Subinterfaces are supported if the parent interface is supported.

* soot.jimple.Expr
  * soot.jimple.AnyNewExpr
    * soot.jimple.NewArrayExpr (also extends soot.jimple.Expr) *
    * soot.jimple.NewExpr (also extends soot.jimple.Expr) *
    * soot.jimple.NewMultiArrayExpr (also extends soot.jimple.Expr)
  * soot.jimple.BinopExpr *
    * soot.jimple.AddExpr
    * soot.jimple.AndExpr
    * soot.jimple.CmpExpr
    * soot.jimple.CmpgExpr
    * soot.jimple.CmplExpr
    * soot.jimple.ConditionExpr
      * soot.jimple.EqExpr
      * soot.jimple.GeExpr
      * soot.jimple.GtExpr
      * soot.jimple.LeExpr
      * soot.jimple.LtExpr
      * soot.jimple.NeExpr
    * soot.jimple.DivExpr
    * soot.jimple.MulExpr
    * soot.jimple.OrExpr
    * soot.jimple.RemExpr
    * soot.jimple.ShlExpr
    * soot.jimple.ShrExpr
    * soot.jimple.SubExpr
    * soot.jimple.UshrExpr
    * soot.jimple.XorExpr
  * soot.jimple.CastExpr *
  * soot.jimple.InstanceOfExpr *
  * soot.jimple.InvokeExpr *
    * soot.jimple.DynamicInvokeExpr
    * soot.jimple.InstanceInvokeExpr
      * soot.jimple.InterfaceInvokeExpr
      * soot.jimple.SpecialInvokeExpr
      * soot.jimple.VirtualInvokeExpr
    * soot.jimple.StaticInvokeExpr
  * soot.jimple.NewArrayExpr (also extends soot.jimple.AnyNewExpr)
  * soot.jimple.NewExpr (also extends soot.jimple.AnyNewExpr)
  * soot.jimple.NewMultiArrayExpr (also extends soot.jimple.AnyNewExpr)
  * soot.jimple.UnopExpr *
    * soot.jimple.LengthExpr
    * soot.jimple.NegExpr
