Decision Log
#	Decision	Why
1	Hyper-V as the on-prem platform	Built into Windows, free, matches Windows Server skills
2	External virtual switch	VMs need internet access to reach Azure Arc endpoints
3	Azure Arc instead of a VPN-only approach	Manage on-prem servers from Azure with Policy and Monitor, without moving workloads
4	Log Analytics for monitoring	Central logs and alerts for both Windows and Linux servers
5	Single resource group	Easy governance and one-step cleanup to control cost
