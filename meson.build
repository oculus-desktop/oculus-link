project(
    'oculus-link',
    'vala', 'c',
    version: '0.1.0',
    license: 'GPL-3.0-or-later',
    meson_version: '>=0.61.0'
)

# Shared by oculus-family and oculus-pairing as a meson subproject, so the two always agree on what is signed and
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

liboculuslink = static_library(
    'oculuslink',
    'src/Protocol.vala', 'src/Tailnet.vala', 'src/Mail.vala', 'src/Client.vala', 'src/Keys.vala',
    dependencies: deps,
    vala_header: 'oculuslink.h',
    vala_vapi: 'oculus-link-1.vapi',
    install: false,
)

# For consumers:
#   link = subproject('oculus-link')
#   add_project_arguments('--vapidir', link.get_variable('oculuslink_vapidir'), '--pkg', 'oculus-link-1', language: 'vala')
oculuslink_vapidir = [meson.current_build_dir(), meson.current_source_dir() / 'vapi']
oculuslink_dep = declare_dependency(
    link_with: liboculuslink,
    include_directories: include_directories('.'),
    dependencies: deps,
)

test('link', executable('test-link', 'tests/TestLink.vala',
    dependencies: [oculuslink_dep],
    vala_args: ['--vapidir', meson.current_build_dir(), '--pkg', 'oculus-link-1'],
    link_with: liboculuslink))
