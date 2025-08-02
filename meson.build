project('vendor-devicetrees')

fs = import('fs')

cpp = find_program('cpp')
dtc = find_program('dtc')

sources = {'bianbu': ['arch/riscv/boot/dts/spacemit/k1-x_deb1.dts']}

foreach vendor : sources.keys()
    cpp_gen = generator(
        cpp,
        output: '@BASENAME@.i',
        arguments: [
            '-nostdinc',
            '-undef',  # Do not define standard macros.
            '-x',
            'assembler-with-cpp',  # Do not guess file type (use assembler as input type).
            '-I',
            '@SOURCE_DIR@' / vendor / 'include',
            '-o',
            '@OUTPUT@',
            '@INPUT@',
        ],
    )

    foreach path : sources.get(vendor)
        dts = fs.name(path)
        dtb = fs.replace_suffix(dts, '.dtb')
        custom_target(
            dtb,
            input: cpp_gen.process(vendor / path),
            output: dtb,
            command: [dtc, '@INPUT@', '-o', '@OUTPUT@'],
            build_by_default: true,
            install: true,
            install_dir: 'devicetree',
        )
    endforeach
endforeach
