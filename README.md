import pandas as pd
import numpy as np
from faker import Faker
import random
from datetime import timedelta

fake = Faker()

# -----------------------------
# Configuration
# -----------------------------
num_records_fact = 500_000
num_records_dim = 500

# -----------------------------
# Generate Dimension Tables (3 columns each for Fact_Diagnosis)
# -----------------------------
def generate_dim_patient(n):
    return pd.DataFrame({
        'P_PatientID': range(1, n+1),
        'PatientName': [fake.name() for _ in range(n)],
        'Gender': [random.choice(['Male','Female']) for _ in range(n)],
        'DOB': [fake.date_of_birth(minimum_age=0, maximum_age=90) for _ in range(n)]
    })

def generate_dim_doctor(n):
    return pd.DataFrame({
        'D_DoctorID': range(1, n+1),
        'DoctorName': [fake.name() for _ in range(n)],
        'Specialty': [random.choice(['Cardiology','Orthopedics','Neurology','General']) for _ in range(n)],
        'ExperienceYears': [random.randint(1,40) for _ in range(n)]
    })

def generate_dim_hospital(n):
    return pd.DataFrame({
        'H_HospitalID': range(1, n+1),
        'HospitalName': [fake.company() for _ in range(n)],
        'City': [fake.city() for _ in range(n)],
        'State': [fake.state() for _ in range(n)]
    })

def generate_dim_department(n):
    return pd.DataFrame({
        'Dept_DepartmentID': range(1, n+1),
        'DepartmentName': [random.choice(['Surgery','Cardiology','Neurology','Orthopedics']) for _ in range(n)],
        'Floor': [random.randint(1,10) for _ in range(n)],
        'HeadDoctorID': [random.randint(1,n) for _ in range(n)]
    })

def generate_dim_diagnosis_code(n):
    return pd.DataFrame({
        'Diag_DiagnosisID': range(1, n+1),
        'DiagnosisName': [fake.word().title() for _ in range(n)],
        'ICD10Code': [fake.bothify(text='???-###') for _ in range(n)],
        'Severity': [random.choice(['Low','Medium','High']) for _ in range(n)]
    })

def generate_dim_insurance(n):
    return pd.DataFrame({
        'I_InsuranceID': range(1, n+1),
        'ProviderName': [fake.company() for _ in range(n)],
        'PolicyType': [random.choice(['Basic','Premium','Gold','Silver']) for _ in range(n)],
        'CoveragePercent': [random.randint(50,100) for _ in range(n)]
    })

def generate_dim_room(n):
    return pd.DataFrame({
        'R_RoomID': range(1, n+1),
        'RoomNumber': [random.randint(100,500) for _ in range(n)],
        'RoomType': [random.choice(['ICU','General','Private']) for _ in range(n)],
        'Floor': [random.randint(1,10) for _ in range(n)]
    })

def generate_dim_equipment(n):
    return pd.DataFrame({
        'E_EquipmentID': range(1, n+1),
        'EquipmentName': [fake.word().title() for _ in range(n)],
        'Category': [random.choice(['Monitoring','Surgical','Support','Imaging']) for _ in range(n)],
        'Cost': [random.randint(1000,50000) for _ in range(n)]
    })

# -----------------------------
# Generate Fact_Diagnosis Table
# -----------------------------
def generate_fact_diagnosis(fact_records, dim_records):
    # Dimension tables
    Dim_Patient_df = generate_dim_patient(dim_records)
    Dim_Doctor_df = generate_dim_doctor(dim_records)
    Dim_Hospital_df = generate_dim_hospital(dim_records)
    Dim_Department_df = generate_dim_department(dim_records)
    Dim_Diagnosis_df = generate_dim_diagnosis_code(dim_records)
    Dim_Insurance_df = generate_dim_insurance(dim_records)
    Dim_Room_df = generate_dim_room(dim_records)
    Dim_Equipment_df = generate_dim_equipment(dim_records)

    # Random foreign keys
    patient_ids = np.random.randint(1, dim_records+1, fact_records)
    doctor_ids = np.random.randint(1, dim_records+1, fact_records)
    hospital_ids = np.random.randint(1, dim_records+1, fact_records)
    department_ids = np.random.randint(1, dim_records+1, fact_records)
    diagnosis_ids = np.random.randint(1, dim_records+1, fact_records)
    insurance_ids = np.random.randint(1, dim_records+1, fact_records)
    room_ids = np.random.randint(1, dim_records+1, fact_records)
    equipment_ids = np.random.randint(1, dim_records+1, fact_records)

    # Fact table base
    fact = pd.DataFrame({
        'DiagnosisVisitID': range(1, fact_records+1),
        'P_PatientID': patient_ids,
        'D_DoctorID': doctor_ids,
        'H_HospitalID': hospital_ids,
        'Dept_DepartmentID': department_ids,
        'Diag_DiagnosisID': diagnosis_ids,
        'I_InsuranceID': insurance_ids,
        'R_RoomID': room_ids,
        'E_EquipmentID': equipment_ids,
        'VisitDate': [fake.date_between(start_date='-5y', end_date='today') for _ in range(fact_records)],
        'SeverityScore': np.random.randint(1,11, fact_records),
        'StayDurationDays': np.random.randint(1,15, fact_records)
    })

    # Merge 3 attributes from each dimension
    fact = fact.merge(Dim_Patient_df[['P_PatientID','PatientName','Gender','DOB']], on='P_PatientID', how='left')
    fact = fact.merge(Dim_Doctor_df[['D_DoctorID','DoctorName','Specialty','ExperienceYears']], on='D_DoctorID', how='left')
    fact = fact.merge(Dim_Hospital_df[['H_HospitalID','HospitalName','City','State']], on='H_HospitalID', how='left')
    fact = fact.merge(Dim_Department_df[['Dept_DepartmentID','DepartmentName','Floor','HeadDoctorID']], on='Dept_DepartmentID', how='left')
    fact = fact.merge(Dim_Diagnosis_df[['Diag_DiagnosisID','DiagnosisName','ICD10Code','Severity']], on='Diag_DiagnosisID', how='left')
    fact = fact.merge(Dim_Insurance_df[['I_InsuranceID','ProviderName','PolicyType','CoveragePercent']], on='I_InsuranceID', how='left')
    fact = fact.merge(Dim_Room_df[['R_RoomID','RoomNumber','RoomType','Floor']], on='R_RoomID', how='left')
    fact = fact.merge(Dim_Equipment_df[['E_EquipmentID','EquipmentName','Category','Cost']], on='E_EquipmentID', how='left')

    return fact

# -----------------------------
# Generate data and save CSV
# -----------------------------
Fact_Diagnosis = generate_fact_diagnosis(num_records_fact, num_records_dim)
Fact_Diagnosis.to_csv('Fact_Diagnosis_Denormalized.csv', index=False)

print("Fact_Diagnosis CSV generated with 500,000 records and 8 IDs with 3 attributes each!")
