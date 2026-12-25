project(
    'oculus-link',
    'vala', 'c',
    version: '27.0',
    license: 'GPL-3.0-or-later',
    meson_version: '>=0.61.0'
)

# Shared by oculus-family and oculus-pairing as a library, so the two always agree on what is signed and
# how. Strings use the consumer's default text domain.
add_project_arguments('-DGETTEXT_PACKAGE="oculus-link"', language: 'c')
valac = meson.get_compiler('vala')
add_project_arguments('--vapidir', meson.current_source_dir() / 'vapi', language: 'vala')

deps = [
    dependency('glib-2.0', version: '>=2.74'),
    dependency('gio-2.0'),
    dependency('json-glib-1.0'),
    dependency('gee-0.8'),
    dependency('libsoup-3.0'),
    meson.get_compiler('c').find_library('sodium', has_headers: 'sodium.h'),
    meson.get_compiler('c').find_library('crypt', has_headers: 'crypt.h'),
    valac.find_library('oculus-sodium', dirs: meson.current_source_dir() / 'vapi', has_headers: []),
]

# The ABI version, not the release: it changes when a public symbol changes incompatibly
liboculuslink = shared_library(
    'oculuslink',
    'src/Protocol.vala', 'src/Tailnet.vala', 'src/Mail.vala', 'src/Client.vala', 'src/Keys.vala',
    dependencies: deps,
    vala_header: 'oculuslink.h',
    vala_vapi: 'oculus-link-1.vapi',
    version: '1.0.0',
    soversion: '1',
    install: true,
    install_dir: [true, get_option('includedir'), get_option('datadir') / 'vala' / 'vapi'],
)

# For consumers: dependency('oculus-link-1')
install_data('vapi/oculus-sodium.vapi', 'vapi/oculus-link-1.deps', install_dir: get_option('datadir') / 'vala' / 'vapi')

import('pkgconfig').generate(
    liboculuslink,
    name: 'oculus-link-1',
    filebase: 'oculus-link-1',
    description: 'Code shared by Oculus Family and Oculus Pairing',
    requires: ['glib-2.0', 'gio-2.0', 'json-glib-1.0', 'gee-0.8', 'libsoup-3.0'],
    libraries_private: ['-lsodium', '-lcrypt'],
)

foreach name, source : {'link': 'tests/TestLink.vala', 'state': 'tests/TestState.vala'}
    test(name, executable('test-' + name, source,
        dependencies: [deps, valac.find_library('posix')],
        include_directories: include_directories('.'),
        vala_args: ['--vapidir', meson.current_build_dir(), '--pkg', 'oculus-link-1'],
        link_with: liboculuslink,
        build_by_default: false))
endforeach
