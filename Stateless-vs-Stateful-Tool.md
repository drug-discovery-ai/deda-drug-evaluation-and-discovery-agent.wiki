On this page, we will discuss the trade-offs between stateless and stateful tool design, and examine where **DEDA** fits within this trade-off.

# Definition of stateless and stateful tool
A stateless tool/application does not have any built-in mechanism to retain its `state` for later use. For example, consider an application that fetches data from a remote location, processes it, displays the results to the user, and then deletes the fetched object. The next time the same data is requested, the tool must repeat the entire process—fetch, process, display, and delete. In this scenario, the `state` refers to the _fetched_ data, which is lost after each execution and must be re-created on every run.

By contrast, if we persist the results in some form of storage, the system becomes stateful. In this case, the tool or application retains previously computed results and can serve them directly without re-fetching or re-processing. In other words, a stateful tool manages to store and reuse state information, reducing redundant work.


