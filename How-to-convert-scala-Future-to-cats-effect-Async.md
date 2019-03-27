`cats.effect.IO.fromFuture` ([source](https://github.com/typelevel/cats-effect/blob/master/core/shared/src/main/scala/cats/effect/IO.scala)) has already solved this problem so here is a copy of the method but modified to use `Async[F]`. 

I recommend to checkout [the following answer](https://stackoverflow.com/a/53703515/398362) on Stackoverflow.

```scala
import cats.implicits._
import cats.effect.Async

import scala.concurrent.ExecutionContext.Implicits.global
import scala.concurrent.Future
import scala.language.higherKinds
import scala.util.{Failure, Left, Right, Success}

object AsyncSupport {

  def fromFuture[F[_]: Async, A](ff: F[Future[A]]): F[A] = {
    ff.flatMap(f => fromFuture(f))
  }

  private def fromFuture[F[_], A](f: Future[A])(implicit F: Async[F]): F[A] = {
    f.value match {
      case Some(result) =>
        result match {
          case Success(a) => F.pure(a)
          case Failure(e) => F.raiseError(e)
        }
      case _ =>
        F.async { cb =>
          f.onComplete(r => cb(r match {
            case Success(a) => Right(a)
            case Failure(e) => Left(e)
          }))
        }
    }
  }
}
```

Recommended usage (make sure to checkout doc of `cats.effect.IO.fromFuture` ([source](https://github.com/typelevel/cats-effect/blob/master/core/shared/src/main/scala/cats/effect/IO.scala)) for nice explanation.
```scala
AsyncSupport.fromFuture(F.catchNonFatal(httpClient.execute(request)))
```