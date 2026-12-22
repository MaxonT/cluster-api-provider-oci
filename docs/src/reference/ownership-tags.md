# Troubleshooting ownership tags

If reconciliation reports `cluster api tags have been modified out of context`,
the provider could not verify that an OCI resource belongs to the cluster. The
message does not by itself prove that someone changed a tag: a resource from a
different cluster can also fail the ownership check.

The provider checks these OCI **free-form** tags on the resource:

| Key | Expected value |
| --- | --- |
| `CreatedBy` | `OCIClusterAPIProvider` |
| `ClusterResourceIdentifier` | The cluster's `spec.ociResourceIdentifier` |

Find the affected resource from the reconciliation context and inspect its
free-form tags in OCI. Compare the identifier with the `OCICluster` or
`OCIManagedCluster` object in the management cluster. Confirm the resource's
ownership before changing tags or resource references; applying another
cluster's identifier to a resource can cause the provider to treat it as its
own. If the ownership is uncertain, investigate the resource's history before
making changes.
