We are using this in place of  `/nerves-project/nerves_system_br`, so the `mix.exs` dependencies for `nerves_system_brick` must be modified to point to this project instead of the original:

Change `mix.exs` in `nerves_system_brick` from:
```
  defp deps do
    [
      {:nerves, "~> 1.9.0", runtime: false},
      {:nerves_system_br, "1.21.1", runtime: false},
      {:nerves_toolchain_arm_unknown_linux_gnueabihf, "~> 1.3.0", runtime: false},
      {:nerves_system_linter, "~> 0.4", only: [:dev, :test], runtime: false},
      {:ex_doc, "~> 0.22", only: [:dev, :test], runtime: false}
    ]
  end
```
To:
```
  defp deps do
    [
      {:nerves, "~> 1.9.0", runtime: false},
      {:nerves_system_br_datum, "1.22.1-datum.1", organization: "datum", runtime: false},
      {:nerves_toolchain_arm_unknown_linux_gnueabihf, "~> 1.3.0", runtime: false},
      {:nerves_system_linter, "~> 0.4", only: [:dev, :test], runtime: false},
      {:ex_doc, "~> 0.22", only: [:dev, :test], runtime: false}
    ]
  end
```
Note: the version of `nerves_system_br_datum` may be different.

Also this package must be published on hex to work, I haven't yet been able to get `nerves_system_brick` to build when using `:path` as the dependency.

To publish on hex:
1. There is nothing to build, just the source code is in the packaage
1. Ensure the project is correct and has the proper `VERSION` file.
1. `mix hex.publish package --organization datum`
1. Enter your local password.
1. The package `nerves_system_br_datum` is now published!

 


