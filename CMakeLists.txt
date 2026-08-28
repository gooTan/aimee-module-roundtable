cmake_minimum_required(VERSION 3.16)
project(aimee_module_roundtable VERSION 0.3.3 LANGUAGES NONE)

include(GNUInstallDirs)
find_program(GO_EXECUTABLE NAMES go REQUIRED)
set(MODULE_BINARY "${CMAKE_CURRENT_BINARY_DIR}/aimee-module-roundtable")
add_custom_command(
    OUTPUT "${MODULE_BINARY}"
    COMMAND ${CMAKE_COMMAND} -E env CGO_ENABLED=0 ${GO_EXECUTABLE} build -trimpath
            -o "${MODULE_BINARY}" ./runtime
    WORKING_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}"
    DEPENDS
        ${CMAKE_CURRENT_SOURCE_DIR}/runtime/main.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/roundtable/chunk.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/roundtable/panel/analysis.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/roundtable/panel/artifact.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/roundtable/panel/audit.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/roundtable/panel/chairman.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/roundtable/panel/contract.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/roundtable/panel/convene.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/roundtable/panel/delegate.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/roundtable/panel/discussion.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/roundtable/panel/response.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/roundtable/panel/result.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/roundtable/panel/store.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/roundtable/review.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/roundtable/reviewer.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/roundtable/roundtable.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/bus/client.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/bus/client_connect.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/bus/concurrent_module_caller.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/bus/module_caller.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/bus/module_protocol.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/bus/module_runtime.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/bus/region.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/bus/ring.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/bus/wire.go
        ${CMAKE_CURRENT_SOURCE_DIR}/config/roundtables/default.json
        ${CMAKE_CURRENT_SOURCE_DIR}/config/roundtables/documentation.json
        ${CMAKE_CURRENT_SOURCE_DIR}/config/roundtables/implementation.json
        ${CMAKE_CURRENT_SOURCE_DIR}/config/roundtables/plan.json
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/delegate/client.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/delegate/event_detail.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/delegate/tool_events.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/acp.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/acp_protocol.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/capabilities.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/chain.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/container.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/containername.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/delegates.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/dockerargs.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/economics.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/economics_stage.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/executor.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/handoff.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/imagegc.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/imagegc_stage.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/isolation.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/isolation_stage.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/launchargs_stage.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/launchplan.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/launchplan_stage.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/namedfiledrift.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/namedfiledrift_stage.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/noopwrite.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/noopwrite_stage.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/patchcoord.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/patchcoord_stage.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/paths.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/permissions.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/permissions_stage.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/proxyguard.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/rescue.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/rescue_json.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/rescue_parse.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/rescue_stage.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/reviewevidence.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/reviewevidence_stage.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/roledefinition.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/rolepolicy.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/routefilter.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/routefilter_stage.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/sandbox.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/sandboximage.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/sandboximage_stage.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/tool_events.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/toolpermissions.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/verify.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/worktreeplan.go
        ${CMAKE_CURRENT_SOURCE_DIR}/server-go/modules/delegates/worktreeplan_stage.go
        ${CMAKE_CURRENT_SOURCE_DIR}/go.mod
        ${CMAKE_CURRENT_SOURCE_DIR}/go.sum
    VERBATIM)
add_custom_target(aimee-module-roundtable ALL DEPENDS "${MODULE_BINARY}")
configure_file(grants/module.grant.in ${CMAKE_CURRENT_BINARY_DIR}/roundtable.grant @ONLY)
install(PROGRAMS "${MODULE_BINARY}" DESTINATION ${CMAKE_INSTALL_BINDIR})
install(FILES ${CMAKE_CURRENT_BINARY_DIR}/roundtable.grant
        DESTINATION ${CMAKE_INSTALL_DATADIR}/aimee/module-grants)
