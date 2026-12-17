# sonic-kne-gcp

SONiC virtual switches on KNE (Kubernetes Network Emulation), running on a single GCP VM, with an Ixia-c traffic generator.

- [GCP_VM_FROM_SCRATCH.md](GCP_VM_FROM_SCRATCH.md): everything from creating the VM to sending traffic through a leaf-spine fabric.
- [topology/leaf-spine-otg.pb.txt](topology/leaf-spine-otg.pb.txt): the KNE topology (2 leaf, 1 spine, Ixia-c with 2 ports).
- [scripts/otg_test.py](scripts/otg_test.py): the snappi traffic test.
- [sonicvs2-kne/SONICVS2_KNE_INSTALL.md](sonicvs2-kne/SONICVS2_KNE_INSTALL.md): what was installed on `sonicvs2-kne`, min-5clos deps, and how OTG works for dataplane testing.
- [sonicvs2-kne/OTG_dataplane_testing_slides.pptx](sonicvs2-kne/OTG_dataplane_testing_slides.pptx): 7-slide NANOG-style deck on OTG + KNE dataplane testing.
