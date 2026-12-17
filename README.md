# sonic-kne-gcp

SONiC virtual switches on KNE (Kubernetes Network Emulation), running on a single GCP VM, with an Ixia-c traffic generator.

- [GCP_VM_FROM_SCRATCH.md](GCP_VM_FROM_SCRATCH.md): everything from creating the VM to sending traffic through a leaf-spine fabric.
- [topology/leaf-spine-otg.pb.txt](topology/leaf-spine-otg.pb.txt): the KNE topology (2 leaf, 1 spine, Ixia-c with 2 ports).
- [scripts/otg_test.py](scripts/otg_test.py): the snappi traffic test.
- [sonicvs2-kne/SONICVS2_KNE_INSTALL.md](sonicvs2-kne/SONICVS2_KNE_INSTALL.md): install notes for sonicvs2-kne, plus a simple OTG traffic-testing explainer.
- [sonicvs2-kne/OTG_dataplane_testing_slides.pptx](sonicvs2-kne/OTG_dataplane_testing_slides.pptx): 7 simple slides: how we send test traffic through the SONiC lab.
