# Briyan-
using UnityEngine; using UnityEngine.UI;  public class SawitGame : MonoBehaviour {     public int uang = 100;     public int jumlahSawit = 0;      public float waktuTumbuh = 5f; // waktu tumbuh (detik)     private bool sedangTumbuh = false;      public Text uangText;     public Text sawitText;     public Text statusText;      void Start()    
