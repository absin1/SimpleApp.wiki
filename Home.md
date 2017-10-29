Welcome to the SimpleApp wiki!

You can build the project using `sbt package` or use the jar in target/scala-2.11 with `spark-submit` to run the application.

This project is a line-by-line from spark 2.2.0 [quickstart](https://spark.apache.org/docs/latest/quick-start.html).

> # Your directory layout should look like this
> $ find .
> .
> ./build.sbt
> ./src
> ./src/main
> ./src/main/scala
> ./src/main/scala/SimpleApp.scala

> # Package a jar containing your application
> $ sbt package
> ...
> [info] Packaging {..}/{..}/target/scala-2.11/simple-project_2.11-1.0.jar

> # Use spark-submit to run your application
> $ YOUR_SPARK_HOME/bin/spark-submit \
>   --class "SimpleApp" \
>   --master local[4] \
>   target/scala-2.11/simple-project_2.11-1.0.jar
> ...
> Lines with a: 46, Lines with b: 23
