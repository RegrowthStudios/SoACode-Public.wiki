Once you have written everything, and feel ready for a pull request, there's a couple last things to check:

#### Builds Successfully

You need to see if the code you have written firstly compiles on every compiler you can get your hands on that we support ([refer to this list](https://github.com/RegrowthStudios/SoACode-Public/wiki/Supported-Compilers)). If your code indeed does compile, great!

_We are looking to set up Travis CI which will automate this step._

#### Zero Warnings (Unless Justifiably Unavoidable)

Pull requests will be accepted ONLY if it introduces **zero warnings**, or introduces warnings which can be justified as unavoidable. This may sound fastidious at first, but due to the nature of the project to not be fastidious on warnings would be to make it harder and harder for contributors to see how they're potentially introducing bugs - as the warnings they introduce will become swamped.